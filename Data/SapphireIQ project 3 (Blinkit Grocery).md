```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```


```python
pd.set_option('display.max_columns',None)
pd.set_option('display.float_format',lambda x:f'{x:,.4f}'if abs(x)<1 else f'{x:,.2f}')
sns.set_theme(style='whitegrid',context='notebook')
plt.rcParams['figure.figsize']=(10, 5)
plt.rcParams['axes.titlesize']=13
plt.rcParams['axes.titleweight']='bold'
```


```python
file_path='BlinkIT Grocery Data.xlsx'
xls=pd.ExcelFile(file_path)
print("sheets available:",xls.sheet_names)
```

    sheets available: ['BlinkIT Grocery Data']
    


```python
raw_df=pd.read_excel(xls,sheet_name='BlinkIT Grocery Data')
df=raw_df.copy()
print(f"dataset shape:{df.shape[0]} rows x {df.shape[1]} columns")
df.head()
```

    dataset shape:8523 rows x 12 columns
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Item Fat Content</th>
      <th>Item Identifier</th>
      <th>Item Type</th>
      <th>Outlet Establishment Year</th>
      <th>Outlet Identifier</th>
      <th>Outlet Location Type</th>
      <th>Outlet Size</th>
      <th>Outlet Type</th>
      <th>Item Visibility</th>
      <th>Item Weight</th>
      <th>Sales</th>
      <th>Rating</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Regular</td>
      <td>FDX32</td>
      <td>Fruits and Vegetables</td>
      <td>2012</td>
      <td>OUT049</td>
      <td>Tier 1</td>
      <td>Medium</td>
      <td>Supermarket Type1</td>
      <td>0.1000</td>
      <td>15.10</td>
      <td>145.48</td>
      <td>5.00</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Low Fat</td>
      <td>NCB42</td>
      <td>Health and Hygiene</td>
      <td>2022</td>
      <td>OUT018</td>
      <td>Tier 3</td>
      <td>Medium</td>
      <td>Supermarket Type2</td>
      <td>0.0086</td>
      <td>11.80</td>
      <td>115.35</td>
      <td>5.00</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Regular</td>
      <td>FDR28</td>
      <td>Frozen Foods</td>
      <td>2016</td>
      <td>OUT046</td>
      <td>Tier 1</td>
      <td>Small</td>
      <td>Supermarket Type1</td>
      <td>0.0259</td>
      <td>13.85</td>
      <td>165.02</td>
      <td>5.00</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Regular</td>
      <td>FDL50</td>
      <td>Canned</td>
      <td>2014</td>
      <td>OUT013</td>
      <td>Tier 3</td>
      <td>High</td>
      <td>Supermarket Type1</td>
      <td>0.0423</td>
      <td>12.15</td>
      <td>126.50</td>
      <td>5.00</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Low Fat</td>
      <td>DRI25</td>
      <td>Soft Drinks</td>
      <td>2015</td>
      <td>OUT045</td>
      <td>Tier 2</td>
      <td>Small</td>
      <td>Supermarket Type1</td>
      <td>0.0340</td>
      <td>19.60</td>
      <td>55.16</td>
      <td>5.00</td>
    </tr>
  </tbody>
</table>
</div>




```python
print("unique SKUs(Item Identifier):",df['Item Identifier'].nunique())
print("unique Item Types:",df['Item Type'].nunique())
print("\nrecords by Item Type:")
print(df['Item Type'].value_counts())
df['Item_Group']=np.where
(
    df['Item Identifier'].str.startswith('NC'),'Non-Consumable',
    np.where(df['Item Identifier'].str.startswith('DR'),'Drinks','Food')
)
print("\nrecords by Item Group:")
print(df['Item_Group'].value_counts())
```

    unique SKUs(Item Identifier): 1559
    unique Item Types: 16
    
    records by Item Type:
    Item Type
    Fruits and Vegetables    1232
    Snack Foods              1200
    Household                 910
    Frozen Foods              856
    Dairy                     682
    Canned                    649
    Baking Goods              648
    Health and Hygiene        520
    Soft Drinks               445
    Meat                      425
    Breads                    251
    Hard Drinks               214
    Others                    169
    Starchy Foods             148
    Breakfast                 110
    Seafood                    64
    Name: count, dtype: int64
    
    records by Item Group:
    Item_Group
    <built-in function where>    8523
    Name: count, dtype: int64
    


```python
print("unique outlets:",df['Outlet Identifier'].nunique())
```

    unique outlets: 10
    


```python
print("\noutlet types:\n",df['Outlet Type'].value_counts())
```

    
    outlet types:
     Outlet Type
    Supermarket Type1    5577
    Grocery Store        1083
    Supermarket Type3     935
    Supermarket Type2     928
    Name: count, dtype: int64
    


```python
print("\noutlet sizes:\n",df['Outlet Size'].value_counts())
```

    
    outlet sizes:
     Outlet Size
    Medium    3631
    Small     3139
    High      1753
    Name: count, dtype: int64
    


```python
print("\noutlet location tiers:\n",df['Outlet Location Type'].value_counts())
```

    
    outlet location tiers:
     Outlet Location Type
    Tier 3    3350
    Tier 2    2785
    Tier 1    2388
    Name: count, dtype: int64
    


```python
print("\nestablishment years:\n",df['Outlet Establishment Year'].value_counts().sort_index())
```

    
    establishment years:
     Outlet Establishment Year
    2011     555
    2012     930
    2014     932
    2015     929
    2016     930
    2017     930
    2018    1463
    2020     926
    2022     928
    Name: count, dtype: int64
    


```python
sales_summary={
    'total_sales': df['Sales'].sum(),
    'mean_sales': df['Sales'].mean(),
    'median_sales': df['Sales'].median(),
    'std_sales': df['Sales'].std(),
    'min_sales': df['Sales'].min(),
    'max_sales': df['Sales'].max(),
    'total_records': len(df)
}
pd.Series(sales_summary).round(2)
```




    total_sales     1,201,681.49
    mean_sales            140.99
    median_sales          143.01
    std_sales              62.28
    min_sales              31.29
    max_sales             266.89
    total_records       8,523.00
    dtype: float64




```python
print(df['Rating'].describe().round(2))
```

    count   8,523.00
    mean        3.97
    std       0.6100
    min         1.00
    25%         4.00
    50%         4.00
    75%         4.20
    max         5.00
    Name: Rating, dtype: float64
    


```python
print("\nRating Value Counts (sorted):")
print(df['Rating'].value_counts().sort_index(ascending=False))
```

    
    Rating Value Counts (sorted):
    Rating
    5.00     427
    4.90      15
    4.80      62
    4.70      79
    4.60     102
    4.50     256
    4.40     340
    4.30     694
    4.20     673
    4.10     524
    4.00    3339
    3.90     302
    3.80     253
    3.70     211
    3.60     150
    3.50     171
    3.40      83
    3.30     121
    3.20      55
    3.10      49
    3.00     193
    2.90      24
    2.80      49
    2.70      21
    2.60      14
    2.50      48
    2.40      11
    2.30      26
    2.20       9
    2.10       4
    2.00      74
    1.90       2
    1.80       5
    1.70       8
    1.50      11
    1.40       1
    1.30       2
    1.20       1
    1.00     114
    Name: count, dtype: int64
    


```python
fig,axes=plt.subplots(1,2,figsize=(12, 4.5))
sns.histplot(df['Sales'],bins=30,kde=True,ax=axes[0],color='#2563EB')
axes[0].set_title('Sales Distribution Across Records')
axes[0].set_xlabel('Sales')

sns.histplot(df['Rating'],bins=15,kde=False,ax=axes[1],color='#7C3AED')
axes[1].set_title('Customer Rating Distribution')
axes[1].set_xlabel('Rating')
plt.tight_layout()
plt.show()
```


    
![png](output_13_0.png)
    



```python
missing_report=pd.DataFrame({
    'Missing_Count':df.isna().sum(),
    'Missing_Pct':(df.isna().mean()*100).round(2)
})
print(missing_report[missing_report['Missing_Count']>0])
```

                 Missing_Count  Missing_Pct
    Item Weight           1463        17.17
    


```python
item_w_mean=df.groupby('Item Identifier')['Item Weight'].transform('mean')
type_w_mean=df.groupby('Item Type')['Item Weight'].transform('mean')
df['Item_Weight_Clean']=(
    df['Item Weight']
    .fillna(item_w_mean)
    .fillna(type_w_mean)
    .fillna(df['Item Weight'].median())
)
print("remaining missing in Item_Weight_Clean:",df['Item_Weight_Clean'].isna().sum())
```

    remaining missing in Item_Weight_Clean: 0
    


```python
print("exact duplicate rows:",df.duplicated().sum())
```

    exact duplicate rows: 0
    


```python
print("duplicate(Item Identifier,Outlet Identifier)pairs:",
      df.duplicated(subset=['Item Identifier','Outlet Identifier']).sum())
```

    duplicate(Item Identifier,Outlet Identifier)pairs: 0
    


```python
sku_consistency=df.groupby('Item Identifier').agg(
    n_types=('Item Type','nunique'),
    n_weights=('Item Weight','nunique')
)
print("SKUs with >1 Item Type:",(sku_consistency['n_types'] > 1).sum())
print("SKUs with >1 Item Weight:",(sku_consistency['n_weights']>1).sum())
```

    SKUs with >1 Item Type: 0
    SKUs with >1 Item Weight: 0
    


```python
for col in ['Item Visibility','Item_Weight_Clean','Sales','Rating']:
    q1,q3=df[col].quantile([0.25, 0.75])
    iqr=q3-q1
    low,high=q1-1.5*iqr,q3+1.5*iqr
    n_out=((df[col]<low)|(df[col]>high)).sum()
    print(f"{col:18s}|IQR outliers:{n_out:4d}|Bounds:[{low:.4f},{high:.4f}]")

df['Zero_Visibility_Flag']=df['Item Visibility']==0
print("Zero visibility rows:",df['Zero_Visibility_Flag'].sum())
```

    Item Visibility   |IQR outliers: 144|Bounds:[-0.0744,0.1960]
    Item_Weight_Clean |IQR outliers:   0|Bounds:[-3.3125,28.9475]
    Sales             |IQR outliers:   0|Bounds:[-43.8993,323.3695]
    Rating            |IQR outliers:1931|Bounds:[3.7000,4.5000]
    Zero visibility rows: 526
    


```python
outlet_size_audit=df.groupby('Outlet Identifier')['Outlet Size'].unique()
print("\nunique outlet size values per outlet identifier:")
print(outlet_size_audit[outlet_size_audit.apply(len)>1])
```

    
    unique outlet size values per outlet identifier:
    Outlet Identifier
    OUT010    [Small, Medium, High]
    OUT017    [Small, Medium, High]
    OUT045    [Small, Medium, High]
    Name: Outlet Size, dtype: object
    


```python
fat_map={
    'Low Fat': 'Low Fat',
    'LF': 'Low Fat',
    'low fat': 'Low Fat',
    'Regular': 'Regular',
    'reg': 'Regular'
}
df['Item_Fat_Content_Clean']=df['Item Fat Content'].map(fat_map)
df['Outlet_Age']=df['Outlet Establishment Year'].max()-df['Outlet Establishment Year']

print("cleaned item fat content counts:")
print(df['Item_Fat_Content_Clean'].value_counts())
```

    cleaned item fat content counts:
    Item_Fat_Content_Clean
    Low Fat    5517
    Regular    3006
    Name: count, dtype: int64
    


```python
total_sales=df['Sales'].sum()
cat_perf=(
    df.groupby('Item Type')
    .agg(
        records=('Sales', 'count'),
        total_sales=('Sales', 'sum'),
        avg_sales=('Sales', 'mean'),
        avg_rating=('Rating', 'mean')
    )
    .assign(sales_share_pct=lambda x:(x['total_sales']/total_sales)*100)
    .sort_values('total_sales',ascending=False)
)
print(cat_perf.round(2))
```

                           records  total_sales  avg_sales  avg_rating  \
    Item Type                                                            
    Fruits and Vegetables     1232   178,124.08     144.58        3.96   
    Snack Foods               1200   175,433.92     146.19        3.95   
    Household                  910   135,976.53     149.42        4.00   
    Frozen Foods               856   118,558.88     138.50        3.97   
    Dairy                      682   101,276.46     148.50        3.97   
    Canned                     649    90,706.73     139.76        3.99   
    Baking Goods               648    81,894.74     126.38        3.98   
    Health and Hygiene         520    68,025.84     130.82        3.99   
    Meat                       425    59,449.86     139.88        4.02   
    Soft Drinks                445    58,514.17     131.49        3.92   
    Breads                     251    35,379.12     140.95        3.88   
    Hard Drinks                214    29,334.68     137.08        3.91   
    Others                     169    22,451.89     132.85        3.95   
    Starchy Foods              148    21,880.03     147.84        3.92   
    Breakfast                  110    15,596.70     141.79        3.93   
    Seafood                     64     9,077.87     141.84        3.96   
    
                           sales_share_pct  
    Item Type                               
    Fruits and Vegetables            14.82  
    Snack Foods                      14.60  
    Household                        11.32  
    Frozen Foods                      9.87  
    Dairy                             8.43  
    Canned                            7.55  
    Baking Goods                      6.82  
    Health and Hygiene                5.66  
    Meat                              4.95  
    Soft Drinks                       4.87  
    Breads                            2.94  
    Hard Drinks                       2.44  
    Others                            1.87  
    Starchy Foods                     1.82  
    Breakfast                         1.30  
    Seafood                         0.7600  
    


```python
fat_perf=(
    df.groupby('Item_Fat_Content_Clean')
    .agg(Records=('Sales','count'),Total_Sales=('Sales','sum'),Avg_Sales=('Sales','mean'),Avg_Rating=('Rating','mean'))
    .assign(Sales_Share_Pct=lambda x:(x['Total_Sales']/total_sales)*100)
)
print("\nfat content performance:\n",fat_perf.round(2))
```

    
    fat content performance:
                             Records  Total_Sales  Avg_Sales  Avg_Rating  \
    Item_Fat_Content_Clean                                                
    Low Fat                    5517   776,319.69     140.71        3.97   
    Regular                    3006   425,361.80     141.50        3.97   
    
                            Sales_Share_Pct  
    Item_Fat_Content_Clean                   
    Low Fat                           64.60  
    Regular                           35.40  
    


```python
for dim in ['Outlet Type','Outlet Size','Outlet Location Type']:
    perf=(
        df.groupby(dim)
        .agg(Records=('Sales','count'),Total_Sales=('Sales','sum'),Avg_Sales=('Sales','mean'),Avg_Rating=('Rating','mean'))
        .assign(Sales_Share_Pct=lambda x:(x['Total_Sales']/total_sales)*100)
        .sort_values('Total_Sales',ascending=False)
    )
    print(f"\n--- {dim} ---")
    print(perf.round(2))
```

    
    --- Outlet Type ---
                       Records  Total_Sales  Avg_Sales  Avg_Rating  \
    Outlet Type                                                      
    Supermarket Type1     5577   787,549.89     141.21        3.96   
    Grocery Store         1083   151,939.15     140.29        3.99   
    Supermarket Type2      928   131,477.78     141.68        3.97   
    Supermarket Type3      935   130,714.67     139.80        3.95   
    
                       Sales_Share_Pct  
    Outlet Type                         
    Supermarket Type1            65.54  
    Grocery Store                12.64  
    Supermarket Type2            10.94  
    Supermarket Type3            10.88  
    
    --- Outlet Size ---
                 Records  Total_Sales  Avg_Sales  Avg_Rating  Sales_Share_Pct
    Outlet Size                                                              
    Medium          3631   507,895.74     139.88        3.98            42.27
    Small           3139   444,794.17     141.70        3.96            37.01
    High            1753   248,991.59     142.04        3.95            20.72
    
    --- Outlet Location Type ---
                          Records  Total_Sales  Avg_Sales  Avg_Rating  \
    Outlet Location Type                                                
    Tier 3                   3350   472,133.03     140.94        3.96   
    Tier 2                   2785   393,150.65     141.17        3.96   
    Tier 1                   2388   336,397.81     140.87        3.98   
    
                          Sales_Share_Pct  
    Outlet Location Type                   
    Tier 3                          39.29  
    Tier 2                          32.72  
    Tier 1                          27.99  
    


```python
q75,q25=df['Sales'].quantile([0.75,0.25])
top_sales=df[df['Sales']>=q75]
low_sales=df[df['Sales']<=q25]

comparison=pd.DataFrame({
    'Top_25%_Sales_Rows':[
        len(top_sales),
        top_sales['Sales'].mean(),
        top_sales['Item Visibility'].mean(),
        top_sales['Item_Weight_Clean'].mean(),
        top_sales['Rating'].mean()
    ],
    'Bottom_25%_Sales_Rows':[
        len(low_sales),
        low_sales['Sales'].mean(),
        low_sales['Item Visibility'].mean(),
        low_sales['Item_Weight_Clean'].mean(),
        low_sales['Rating'].mean()
    ]
}, index=['Row_Count','Avg_Sales','Avg_Visibility','Avg_Weight_Clean','Avg_Rating'])
print(comparison.round(4))
```

                      Top_25%_Sales_Rows  Bottom_25%_Sales_Rows
    Row_Count                   2,131.00               2,131.00
    Avg_Sales                     222.81                  61.94
    Avg_Visibility                0.0662                 0.0663
    Avg_Weight_Clean               13.07                  12.81
    Avg_Rating                      3.97                   3.97
    


```python
total_sales=df['Sales'].sum()

cat_perf=(
    df.groupby('Item Type')
    .agg(
        Records=('Sales', 'count'),
        Total_Sales=('Sales', 'sum'),
        Avg_Sales=('Sales', 'mean'),
        Avg_Rating=('Rating', 'mean')
    )
    .assign(Sales_Share_Pct=lambda x: (x['Total_Sales'] / total_sales) * 100)
    .sort_values('Total_Sales', ascending=False)
)

top_10_skus=(
    df.groupby(['Item Identifier', 'Item Type', 'Item_Fat_Content_Clean'])
    .agg(
        Records=('Sales', 'count'),
        Total_Sales=('Sales', 'sum'),
        Avg_Sales=('Sales', 'mean'),
        Avg_Rating=('Rating', 'mean')
    )
    .sort_values('Total_Sales', ascending=False)
    .head(10)
)
print("Top 10 SKUs by Total Sales:\n", top_10_skus.round(2))

plt.figure(figsize=(10, 5))
cat_plot = cat_perf.sort_values('Total_Sales', ascending=True)
plt.barh(cat_plot.index, cat_plot['Total_Sales'], color='#1D4ED8')
plt.title('Total Sales by Item Type (Lowest to Highest)')
plt.xlabel('Total Sales')
plt.tight_layout()
plt.show()
```

    Top 10 SKUs by Total Sales:
                                                                   Records  \
    Item Identifier Item Type             Item_Fat_Content_Clean            
    FDU12           Baking Goods          Regular                       9   
    FDT07           Fruits and Vegetables Regular                       9   
    NCQ06           Household             Low Fat                       9   
    FDL58           Snack Foods           Regular                       8   
    NCB31           Household             Low Fat                       8   
    FDX31           Fruits and Vegetables Regular                       9   
    FDF05           Frozen Foods          Low Fat                       8   
    FDR59           Breads                Regular                       8   
    FDP28           Frozen Foods          Regular                       8   
    FDA04           Frozen Foods          Regular                       8   
    
                                                                  Total_Sales  \
    Item Identifier Item Type             Item_Fat_Content_Clean                
    FDU12           Baking Goods          Regular                    2,371.01   
    FDT07           Fruits and Vegetables Regular                    2,306.90   
    NCQ06           Household             Low Fat                    2,294.71   
    FDL58           Snack Foods           Regular                    2,111.65   
    NCB31           Household             Low Fat                    2,104.73   
    FDX31           Fruits and Vegetables Regular                    2,104.46   
    FDF05           Frozen Foods          Low Fat                    2,103.13   
    FDR59           Breads                Regular                    2,096.58   
    FDP28           Frozen Foods          Regular                    2,087.85   
    FDA04           Frozen Foods          Regular                    2,072.07   
    
                                                                  Avg_Sales  \
    Item Identifier Item Type             Item_Fat_Content_Clean              
    FDU12           Baking Goods          Regular                    263.45   
    FDT07           Fruits and Vegetables Regular                    256.32   
    NCQ06           Household             Low Fat                    254.97   
    FDL58           Snack Foods           Regular                    263.96   
    NCB31           Household             Low Fat                    263.09   
    FDX31           Fruits and Vegetables Regular                    233.83   
    FDF05           Frozen Foods          Low Fat                    262.89   
    FDR59           Breads                Regular                    262.07   
    FDP28           Frozen Foods          Regular                    260.98   
    FDA04           Frozen Foods          Regular                    259.01   
    
                                                                  Avg_Rating  
    Item Identifier Item Type             Item_Fat_Content_Clean              
    FDU12           Baking Goods          Regular                       4.14  
    FDT07           Fruits and Vegetables Regular                       4.00  
    NCQ06           Household             Low Fat                       4.12  
    FDL58           Snack Foods           Regular                       3.86  
    NCB31           Household             Low Fat                       3.84  
    FDX31           Fruits and Vegetables Regular                       4.06  
    FDF05           Frozen Foods          Low Fat                       3.90  
    FDR59           Breads                Regular                       3.79  
    FDP28           Frozen Foods          Regular                       4.21  
    FDA04           Frozen Foods          Regular                       4.15  
    


    
![png](output_26_1.png)
    



```python
outlet_rank=(
    df.groupby(['Outlet Identifier', 'Outlet Type', 'Outlet Location Type', 'Outlet Establishment Year'])
    .agg(Records=('Sales', 'count'), Total_Sales=('Sales', 'sum'), Avg_Sales=('Sales', 'mean'), Avg_Rating=('Rating', 'mean'))
    .assign(Sales_Share_Pct=lambda x: (x['Total_Sales'] / total_sales) * 100)
    .sort_values('Total_Sales', ascending=False)
)
print(outlet_rank.round(2))
```

                                                                                        Records  \
    Outlet Identifier Outlet Type       Outlet Location Type Outlet Establishment Year            
    OUT035            Supermarket Type1 Tier 2               2017                           930   
    OUT046            Supermarket Type1 Tier 1               2016                           930   
    OUT013            Supermarket Type1 Tier 3               2014                           932   
    OUT018            Supermarket Type2 Tier 3               2022                           928   
    OUT045            Supermarket Type1 Tier 2               2015                           929   
    OUT027            Supermarket Type3 Tier 3               2018                           935   
    OUT049            Supermarket Type1 Tier 1               2012                           930   
    OUT017            Supermarket Type1 Tier 2               2020                           926   
    OUT010            Grocery Store     Tier 3               2011                           555   
    OUT019            Grocery Store     Tier 1               2018                           528   
    
                                                                                        Total_Sales  \
    Outlet Identifier Outlet Type       Outlet Location Type Outlet Establishment Year                
    OUT035            Supermarket Type1 Tier 2               2017                        133,103.91   
    OUT046            Supermarket Type1 Tier 1               2016                        132,113.37   
    OUT013            Supermarket Type1 Tier 3               2014                        131,809.02   
    OUT018            Supermarket Type2 Tier 3               2022                        131,477.78   
    OUT045            Supermarket Type1 Tier 2               2015                        130,942.78   
    OUT027            Supermarket Type3 Tier 3               2018                        130,714.67   
    OUT049            Supermarket Type1 Tier 1               2012                        130,476.86   
    OUT017            Supermarket Type1 Tier 2               2020                        129,103.96   
    OUT010            Grocery Store     Tier 3               2011                         78,131.57   
    OUT019            Grocery Store     Tier 1               2018                         73,807.58   
    
                                                                                        Avg_Sales  \
    Outlet Identifier Outlet Type       Outlet Location Type Outlet Establishment Year              
    OUT035            Supermarket Type1 Tier 2               2017                          143.12   
    OUT046            Supermarket Type1 Tier 1               2016                          142.06   
    OUT013            Supermarket Type1 Tier 3               2014                          141.43   
    OUT018            Supermarket Type2 Tier 3               2022                          141.68   
    OUT045            Supermarket Type1 Tier 2               2015                          140.95   
    OUT027            Supermarket Type3 Tier 3               2018                          139.80   
    OUT049            Supermarket Type1 Tier 1               2012                          140.30   
    OUT017            Supermarket Type1 Tier 2               2020                          139.42   
    OUT010            Grocery Store     Tier 3               2011                          140.78   
    OUT019            Grocery Store     Tier 1               2018                          139.79   
    
                                                                                        Avg_Rating  \
    Outlet Identifier Outlet Type       Outlet Location Type Outlet Establishment Year               
    OUT035            Supermarket Type1 Tier 2               2017                             3.94   
    OUT046            Supermarket Type1 Tier 1               2016                             3.96   
    OUT013            Supermarket Type1 Tier 3               2014                             3.95   
    OUT018            Supermarket Type2 Tier 3               2022                             3.97   
    OUT045            Supermarket Type1 Tier 2               2015                             3.96   
    OUT027            Supermarket Type3 Tier 3               2018                             3.95   
    OUT049            Supermarket Type1 Tier 1               2012                             3.99   
    OUT017            Supermarket Type1 Tier 2               2020                             3.98   
    OUT010            Grocery Store     Tier 3               2011                             3.98   
    OUT019            Grocery Store     Tier 1               2018                             4.00   
    
                                                                                        Sales_Share_Pct  
    Outlet Identifier Outlet Type       Outlet Location Type Outlet Establishment Year                   
    OUT035            Supermarket Type1 Tier 2               2017                                 11.08  
    OUT046            Supermarket Type1 Tier 1               2016                                 10.99  
    OUT013            Supermarket Type1 Tier 3               2014                                 10.97  
    OUT018            Supermarket Type2 Tier 3               2022                                 10.94  
    OUT045            Supermarket Type1 Tier 2               2015                                 10.90  
    OUT027            Supermarket Type3 Tier 3               2018                                 10.88  
    OUT049            Supermarket Type1 Tier 1               2012                                 10.86  
    OUT017            Supermarket Type1 Tier 2               2020                                 10.74  
    OUT010            Grocery Store     Tier 3               2011                                  6.50  
    OUT019            Grocery Store     Tier 1               2018                                  6.14  
    


```python
import ipywidgets as widgets
from IPython.display import display, HTML, clear_output

# Ensure clean columns exist even if this section is run standalone
if 'Item_Fat_Content_Clean' not in df.columns:
    fat_map = {'Low Fat': 'Low Fat', 'LF': 'Low Fat', 'low fat': 'Low Fat', 'Regular': 'Regular', 'reg': 'Regular'}
    df['Item_Fat_Content_Clean'] = df['Item Fat Content'].map(fat_map)

# Filter dropdown widgets
outlet_type_dd = widgets.Dropdown(
    options=['All'] + sorted(df['Outlet Type'].unique().tolist()),
    value='All',
    description='Outlet Type:',
    style={'description_width': 'initial'}
)
location_dd = widgets.Dropdown(
    options=['All'] + sorted(df['Outlet Location Type'].unique().tolist()),
    value='All',
    description='Location Tier:',
    style={'description_width': 'initial'}
)
fat_dd = widgets.Dropdown(
    options=['All'] + sorted(df['Item_Fat_Content_Clean'].dropna().unique().tolist()),
    value='All',
    description='Fat Content:',
    style={'description_width': 'initial'}
)
item_type_dd = widgets.Dropdown(
    options=['All'] + sorted(df['Item Type'].unique().tolist()),
    value='All',
    description='Item Type:',
    style={'description_width': 'initial'}
)
reset_btn = widgets.Button(description='Reset Filters', button_style='info', icon='refresh')

dash_out = widgets.Output()

def render_dashboard(*args):
    with dash_out:
        clear_output(wait=True)
        dff = df.copy()
        if outlet_type_dd.value != 'All':
            dff = dff[dff['Outlet Type'] == outlet_type_dd.value]
        if location_dd.value != 'All':
            dff = dff[dff['Outlet Location Type'] == location_dd.value]
        if fat_dd.value != 'All':
            dff = dff[dff['Item_Fat_Content_Clean'] == fat_dd.value]
        if item_type_dd.value != 'All':
            dff = dff[dff['Item Type'] == item_type_dd.value]

        if dff.empty:
            display(HTML("<h4 style='color:#B91C1C;'>No records match the selected filter combination. Click 'Reset Filters'.</h4>"))
            return

        tot_sales = dff['Sales'].sum()
        avg_sales = dff['Sales'].mean()
        n_records = len(dff)
        n_skus = dff['Item Identifier'].nunique()
        avg_rating = dff['Rating'].mean()

        # Styled HTML KPI Scorecard Banner
        kpi_html = f"""
        <div style='font-family:Arial,sans-serif; margin-bottom:14px;'>
          <div style='background:#0F172A; color:#FFFFFF; padding:12px 18px; border-radius:8px 8px 0 0; border-bottom:3px solid #FACC15;'>
            <span style='font-size:16px; font-weight:bold;'>BlinkIT Executive Sales Dashboard</span>
            <span style='font-size:12px; color:#CBD5E1; float:right;'>Sapphire IQ Analytics</span>
          </div>
          <div style='display:grid; grid-template-columns:repeat(5, 1fr); gap:10px; background:#F8FAFC; padding:12px; border:1px solid #E2E8F0; border-radius:0 0 8px 8px;'>
            <div style='background:#FFFFFF; padding:10px; border-left:4px solid #2563EB; border-radius:4px;'>
              <div style='font-size:11px; color:#64748B;'>TOTAL SALES</div>
              <div style='font-size:18px; font-weight:bold; color:#0F172A;'>{tot_sales:,.2f}</div>
            </div>
            <div style='background:#FFFFFF; padding:10px; border-left:4px solid #0D9488; border-radius:4px;'>
              <div style='font-size:11px; color:#64748B;'>AVG SALES / RECORD</div>
              <div style='font-size:18px; font-weight:bold; color:#0F172A;'>{avg_sales:,.2f}</div>
            </div>
            <div style='background:#FFFFFF; padding:10px; border-left:4px solid #7C3AED; border-radius:4px;'>
              <div style='font-size:11px; color:#64748B;'>ACTIVE RECORDS</div>
              <div style='font-size:18px; font-weight:bold; color:#0F172A;'>{n_records:,}</div>
            </div>
            <div style='background:#FFFFFF; padding:10px; border-left:4px solid #D97706; border-radius:4px;'>
              <div style='font-size:11px; color:#64748B;'>UNIQUE SKUs</div>
              <div style='font-size:18px; font-weight:bold; color:#0F172A;'>{n_skus:,}</div>
            </div>
            <div style='background:#FFFFFF; padding:10px; border-left:4px solid #16A34A; border-radius:4px;'>
              <div style='font-size:11px; color:#64748B;'>AVG CUSTOMER RATING</div>
              <div style='font-size:18px; font-weight:bold; color:#0F172A;'>{avg_rating:.2f} / 5.0</div>
            </div>
          </div>
        </div>
        """
        display(HTML(kpi_html))

        # 2x2 Visual Dashboard Grid
        fig, axes = plt.subplots(2, 2, figsize=(14, 9))

        # 1. Top 10 Item Types by Total Sales
        top_cats = dff.groupby('Item Type')['Sales'].sum().sort_values(ascending=True).tail(10)
        axes[0, 0].barh(top_cats.index, top_cats.values, color='#1D4ED8')
        axes[0, 0].set_title('Top Item Types by Total Sales')
        axes[0, 0].set_xlabel('Total Sales')

        # 2. Sales by Outlet Type
        out_type_s = dff.groupby('Outlet Type')['Sales'].sum().sort_values(ascending=True)
        axes[0, 1].barh(out_type_s.index, out_type_s.values, color='#0F766E')
        axes[0, 1].set_title('Total Sales by Outlet Type')
        axes[0, 1].set_xlabel('Total Sales')

        # 3. Sales Share by Fat Content (Donut)
        fat_s = dff.groupby('Item_Fat_Content_Clean')['Sales'].sum()
        axes[1, 0].pie(fat_s.values, labels=fat_s.index, autopct='%1.1f%%', startangle=90,
                       colors=['#2563EB', '#F59E0B'], wedgeprops={'width': 0.45})
        axes[1, 0].set_title('Sales Share by Fat Content')

        # 4. Sales by Outlet Location Tier & Size
        loc_size = dff.pivot_table(index='Outlet Location Type', columns='Outlet Size', values='Sales', aggfunc='sum', fill_value=0)
        loc_size.plot(kind='bar', ax=axes[1, 1], color=['#3B82F6', '#10B981', '#8B5CF6'], rot=0)
        axes[1, 1].set_title('Sales by Location Tier & Outlet Size')
        axes[1, 1].set_xlabel('Outlet Location Tier')
        axes[1, 1].set_ylabel('Total Sales')

        plt.tight_layout()
        plt.show()

def on_reset(_):
    outlet_type_dd.value = 'All'
    location_dd.value = 'All'
    fat_dd.value = 'All'
    item_type_dd.value = 'All'

for w in [outlet_type_dd, location_dd, fat_dd, item_type_dd]:
    w.observe(render_dashboard, names='value')
reset_btn.on_click(on_reset)

controls = widgets.VBox([
    widgets.HBox([outlet_type_dd, location_dd]),
    widgets.HBox([fat_dd, item_type_dd, reset_btn])
])
display(controls, dash_out)
render_dashboard()
```


    VBox(children=(HBox(children=(Dropdown(description='Outlet Type:', options=('All', 'Grocery Store', 'Supermark…



    Output()



```python

```
