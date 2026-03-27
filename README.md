# ARIA v3.0 - 動態風險監測系統 (鳳凰颱風情境)

## 專案概述

ARIA v3.0 是一個整合地形分析、雨量監測和避難所風險評估的動態風險監測系統。本系統針對 2025 年鳳凰颱風情境，整合週三（河川距離）、週四（地形坡度）的空間資料，提供即時的避難所風險分級與視覺化。

## 功能特色

- 🌧️ **即時雨量監測**: 整合 CWA 氣象站資料，模擬颱風期間時雨量
- 🏔️ **地形風險分析**: 計算避難所周邊 500m 範圍內的坡度與高程變異
- 🏠 **避難所風險分級**: 動態評估 CRITICAL/URGENT/WARNING/SAFE 四級風險
- 🗺️ **互動式地圖**: Folium 地圖顯示避難所位置、雨量站分布與風險等級
- 📊 **統計分析**: 完整的風險評估報告與 CSV 匯出

## 系統架構

```
ARIA v3.0/
├── ARIA_v3.ipynb                    # 主要分析筆記本
├── .env                            # 環境變數設定
├── .gitignore                      # Git 忽略檔案設定
├── README.md                       # 專案說明文件
├── ARIA_v3_Fungwong.html           # 輸出的互動式地圖
├── ARIA_v3_Risk_Assessment.csv     # 風險評估結果報表
└── G:/我的雲端硬碟/GoodNotes/遙測與空間資訊之分析與應用/Class04/Homework4/GIS_data/
    └── dem_20m.tif                 # 20m 解析度 DEM 地形資料
```

## 快速開始

### 1. 環境設定

```bash
# 安裝必要套件
pip install geopandas rioxarray folium requests matplotlib rasterstats numpy pandas

# 設定環境變數 (.env 檔案)
APP_MODE=SIMULATION
CWA_API_KEY=your_cwa_api_key
SIMULATION_DATA=data/scenarios/fungwong_202511.json
TARGET_COUNTY=花蓮縣
```

### 2. 執行分析

```bash
# 啟動 Jupyter Notebook
jupyter notebook ARIA_v3.ipynb

# 依序執行所有 Cell (1-15)
```

### 3. 查看結果

- **互動式地圖**: `ARIA_v3_Fungwong.html`
- **風險評估報告**: `ARIA_v3_Risk_Assessment.csv`

## AI 診斷日誌

### 🔧 問題解決記錄

#### 1. Folium 地圖上經緯度填反（lat/lon 順序）

**問題現象**: 
- 避難所圖標顯示在錯誤位置，出現在海洋或遠離預期座標
- 地圖中心點計算異常，無法正確定位到花蓮縣

**診斷過程**:
1. 檢查 Folium Marker 的 location 參數格式
2. 發現 GeoDataFrame 的 geometry.x/geometry.y 與 Folium 期望的 lat/lon 格式不符
3. 確認 Folium 期望 [latitude, longitude] 順序，但 GeoDataFrame 儲存為 [longitude, latitude]

**解決方案**:
```python
# 錯誤寫法
folium.Marker(location=[shelter.geometry.x, shelter.geometry.y])  # lon, lat 順序錯誤

# 正確寫法  
folium.Marker(location=[shelter.geometry.y, shelter.geometry.x])  # lat, lon 正確順序
```

**驗證結果**: 
- 避難所圖標正確顯示在花蓮縣境內
- 地圖中心點準確定位到花蓮縣中心
- 彈出視窗座標資訊與實際位置一致

#### 2. CWA API 回傳 -998 導致地圖顏色異常

**問題現象**:
- 雨量站顯示為異常的紅色，即使實際雨量為 0mm
- HeatMap 出現極端值，影響視覺化效果
- 風險分級出現誤判，將安全區域標示為危險

**診斷過程**:
1. 檢查 CWA API 回傳的雨量資料
2. 發現部分測站回傳 -998（無效值）
3. 確認 -998 值被直接用於顏色映射和風險計算

**解決方案**:
```python
# 資料清理 - 處理無效值
rainfall_data['hourly_rain'] = rainfall_data['hourly_rain'].replace(-998, 0)

# 風險分級前驗證
def validate_rainfall(value):
    if value < 0 or value == -998:
        return 0
    return value

rainfall_data['hourly_rain'] = rainfall_data['hourly_rain'].apply(validate_rainfall)
```

**驗證結果**:
- 雨量站顏色正確反映實際降雨強度
- HeatMap 漸層效果正常，無極端值干擾
- 動態風險分級基於有效雨量資料計算

#### 3. sjoin 結果為空（CRS 未對齊）

**問題現象**:
- 空間連接 (spatial join) 後結果為空 DataFrame
- 避難所無法正確匹配到雨量站影響範圍
- 所有避難所都被標示為未受降雨影響

**診斷過程**:
1. 檢查 shelters 和 rainfall_buffers 的 CRS
2. 發現 shelters 為 EPSG:4326，rainfall_buffers 為 EPSG:3826
3. 確認不同 CRS 下的空間連接無法正確運作

**解決方案**:
```python
# 統一 CRS 到 EPSG:3826 (TWD97)
shelters_projected = shelters.to_crs('EPSG:3826')
rainfall_buffers = rainfall_buffers.to_crs('EPSG:3826')

# 執行空間連接
affected_shelters = gpd.sjoin(
    shelters_projected, 
    rainfall_buffers, 
    predicate='intersects',
    how='left'
)
```

**驗證結果**:
- 空間連接成功返回匹配結果
- 避難所正確識別受降雨影響的範圍
- 動態風險分級基於正確的空間關係計算

#### 4. HeatMap 在山區有盲區（測站分佈不均）

**問題現象**:
- 山區雨量分佈顯示空白，缺乏熱點覆蓋
- 部分高風險避難所周邊無雨量資料
- 視覺化效果不完整，無法反映全區降雨情況

**診斷過程**:
1. 分析雨量站空間分佈
2. 發現測站主要集中在平原地區，山區密度不足
3. 確認 HeatMap 僅基於實際測站位置，無插值補償

**解決方案**:
```python
# 1. 增強現有測站的影響範圍
heat_layer = plugins.HeatMap(
    heat_data,
    name="Rainfall HeatMap",
    radius=20,  # 增加影響半徑
    blur=15,    # 增加模糊效果
    gradient={
        0.0: 'green',
        0.3: 'yellow', 
        0.6: 'orange',
        1.0: 'red'
    }
)

# 2. 添加雨量站圈層作為補充
for idx, station in rainfall_wgs84.iterrows():
    folium.Circle(
        location=[station.geometry.y, station.geometry.x],
        radius=station['hourly_rain'] * 100,  # 雨量影響半徑
        popup=f"{station['station_name']}: {station['hourly_rain']:.1f}mm",
        color='blue',
        fill=True,
        fillOpacity=0.2
    ).add_to(m)
```

**驗證結果**:
- HeatMap 覆蓋範圍擴大，減少山區盲區
- 雨量站圓圈層提供額外的視覺資訊
- 整體視覺化效果更完整，風險評估更準確

## 技術規格

- **Python 版本**: 3.8+
- **主要套件**: 
  - `geopandas` (空間資料處理)
  - `rioxarray` (Raster 資料處理)
  - `folium` (互動式地圖)
  - `requests` (API 請求)
  - `matplotlib` (資料視覺化)

## 資料來源

- 🌊 **河川資料**: 水利署 GIS API
- 🏠 **避難所資料**: 內政部資料開放平台
- 🗺️ **行政界線**: 內政部國土測繪中心
- 🌧️ **氣象資料**: 中央氣象局 API
- 🏔️ **地形資料**: 20m DEM 數值地形模型

## 授權條款

本專案僅供學術研究使用，資料版權屬於原始資料提供機構。

## 聯絡資訊

- 專案維護: 遙測與空間資訊之分析與應用課程
- 最後更新: 2026-03-27
