Welcome to the training wiki!
``` sql
SELECT
    CONCAT( ' | ', b.order_number, ' | ', b.category, ' | ', b.caption, ' | ' ),
    GROUP_CONCAT(c.table_name),
    ' | '
FROM
    t_olap_cube_table a,
    t_olap_cube b,
    t_olap_table c
WHERE
    b.owner_key = - 10001
    AND a.cube_id = b.id
    AND a.table_id = c.id
    AND c.table_name != 'olap_date'
    AND b.category IS NOT NULL
GROUP BY
    b.category,
    b.caption,
    b.id,
    b.order_number
ORDER BY
    b.order_number
```

| 序号 | 分类 | 主题 | 表名 |
|--------|--------|--------|--------|
 | 1 | 店铺数据主题 | 店铺基础数据 | base_shop_base	 | 
 | 2 | 店铺数据主题 | 店铺分平台数据 | base_visit_platform_base,dim_gmv_platform	 | 
 | 3 | 店铺数据主题 | 店铺评价DSR数据 | base_shop_comment_base	 | 
 | 4 | 店铺数据主题 | 店铺PC流量来源数据 | dim_src_v2,base_src_effect_base_v2	 | 
 | 4 | 店铺数据主题 | 店铺PC流量来源数据(旧) | base_src_effect_base,dim_src	 | 
 | 5 | 店铺数据主题 | 店铺无线来源数据 | shop_wireless_platform_src_v2	 | 
 | 6 | 店铺数据主题 | 店铺分平台地域数据 | shop_platform_region,dim_gmv_platform,dim_region	 | 
 | 7 | 店铺数据主题 | 店铺分平台时段数据 | shop_platform_h,dim_gmv_platform	 | 
 | 8 | 店铺数据主题 | 店铺分新老客数据 | shop_trade_repeat	 | 
 | 9 | 店铺数据主题 | 店铺分平台和新老客数据 | shop_platform_trade_repeat	 | 
 | 10 | 商品数据主题 | 商品基础数据 | auction_base,dim_auction,dim_seller_cid	 | 
 | 11 | 商品数据主题 | 商品分新老客户数据 | auction_trade_repeat,dim_is_trade_repeat,dim_auction,dim_seller_cid	 | 
 | 12 | 商品数据主题 | 商品PC流量来源数据 | dim_seller_cid,dim_auction,dim_src_v2,auction_pc_src_effect_v2	 | 
 | 12 | 商品数据主题 | 商品PC流量来源数据(旧) | auction_pc_src_effect,dim_src,dim_auction,dim_seller_cid	 | 
 | 13 | 商品数据主题 | 商品评价DSR数据 | auction_dsr_comment,dim_auction,dim_seller_cid	 | 
 | 14 | 商品数据主题 | 商品关联数据 | auction_asso,dim_auction,dim_seller_cid,dim_auction	 | 
 | 15 | 商品数据主题 | 商品分平台促销数据 | auction_platform_plot_trade,dim_gmv_platform,dim_plot_type,dim_auction,dim_seller_cid	 | 
 | 16 | 商品数据主题 | 商品PC搜索关键词数据 | auction_keywords,dim_auction,dim_seller_cid	 | 
 | 17 | 商品数据主题 | 商品无线搜索关键词数据 | auction_app_query_effect,dim_auction,dim_seller_cid	 | 
 | 18 | 商品数据主题 | 商品SKU数据 | auction_sku_base,dim_sku_view,dim_sku	 | 
 | 19 | 商品数据主题 | 商品分平台数据 | auction_platform,dim_gmv_platform,dim_auction,dim_seller_cid	 | 
 | 20 | 订单数据主题 | 主订单数据 | shop_order_detail	 | 
 | 21 | 订单数据主题 | 商品明细订单数据 | shop_sub_order_detail,dim_auction,dim_cid,dim_seller_cid,dim_sku	 | 
 | 22 | 客户RFM数据主题 | 客户RFM数据 | customer_rfm	 | 
 | 23 | 会员数据主题 | 会员成交数据 | pay_buyer_distribute,dim_themonth	 | 
 | 24 | 分销数据主题 | 分销主订单数据 | purchase_dealer_order_detail	 | 
 | 25 | 分销数据主题 | 分销产品明细订单数据 | purchase_dealer_sub_order_detail,dim_fenxiao_product	 | 
 | 26 | 站外流量数据主题 | 搜索引擎流量来源数据 | outside_refer_url_keywords,dim_access_type,dim_search_engine	 | 
 | 27 | 站外流量数据主题 | 站外流量来源数据 | outside_refer_url_source,dim_access_type	 | 
 | 28 | 赤兔数据主题 | 赤兔店铺绩效数据 | chitu_shop_kpi	 | 
 | 29 | 赤兔数据主题 | 赤兔客服绩效数据 | chitu_wangwang_kpi	 | 


| 序号 | 分类 | 主题 | 表名 |
|--------|--------|--------|--------
 | 1 | 店铺数据主题 | 店铺基础数据 | select * from base_shop_base;
 | 2 | 店铺数据主题 | 店铺分平台数据 | select * from base_visit_platform_base;select * from dim_gmv_platform;
 | 3 | 店铺数据主题 | 店铺评价DSR数据 | select * from base_shop_comment_base;
 | 4 | 店铺数据主题 | 店铺PC流量来源数据 | select * from dim_src_v2;select * from base_src_effect_base_v2;
 | 4 | 店铺数据主题 | 店铺PC流量来源数据(旧) | select * from base_src_effect_base;select * from dim_src;
 | 5 | 店铺数据主题 | 店铺无线来源数据 | select * from shop_wireless_platform_src_v2;
 | 6 | 店铺数据主题 | 店铺分平台地域数据 | select * from shop_platform_region;select * from dim_gmv_platform;select * from dim_region;
 | 7 | 店铺数据主题 | 店铺分平台时段数据 | select * from shop_platform_h;select * from dim_gmv_platform;
 | 8 | 店铺数据主题 | 店铺分新老客数据 | select * from shop_trade_repeat;
 | 9 | 店铺数据主题 | 店铺分平台和新老客数据 | select * from shop_platform_trade_repeat;
 | 10 | 商品数据主题 | 商品基础数据 | select * from auction_base;select * from dim_auction;select * from dim_seller_cid;
 | 11 | 商品数据主题 | 商品分新老客户数据 | select * from auction_trade_repeat;select * from dim_is_trade_repeat;select * from dim_auction;select * from dim_seller_cid;
 | 12 | 商品数据主题 | 商品PC流量来源数据 | select * from dim_seller_cid;select * from dim_auction;select * from dim_src_v2;select * from auction_pc_src_effect_v2;
 | 12 | 商品数据主题 | 商品PC流量来源数据(旧) | select * from auction_pc_src_effect;select * from dim_src;select * from dim_auction;select * from dim_seller_cid;
 | 13 | 商品数据主题 | 商品评价DSR数据 | select * from auction_dsr_comment;select * from dim_auction;select * from dim_seller_cid;
 | 14 | 商品数据主题 | 商品关联数据 | select * from auction_asso;select * from dim_auction;select * from dim_seller_cid;select * from dim_auction;
 | 15 | 商品数据主题 | 商品分平台促销数据 | select * from auction_platform_plot_trade;select * from dim_gmv_platform;select * from dim_plot_type;select * from dim_auction;select * from dim_seller_cid;
 | 16 | 商品数据主题 | 商品PC搜索关键词数据 | select * from auction_keywords;select * from dim_auction;select * from dim_seller_cid;
 | 17 | 商品数据主题 | 商品无线搜索关键词数据 | select * from auction_app_query_effect;select * from dim_auction;select * from dim_seller_cid;
 | 18 | 商品数据主题 | 商品SKU数据 | select * from auction_sku_base;select * from dim_sku_view;select * from dim_sku;
 | 19 | 商品数据主题 | 商品分平台数据 | select * from auction_platform;select * from dim_gmv_platform;select * from dim_auction;select * from dim_seller_cid;
 | 20 | 订单数据主题 | 主订单数据 | select * from shop_order_detail;
 | 21 | 订单数据主题 | 商品明细订单数据 | select * from shop_sub_order_detail;select * from dim_auction;select * from dim_cid;select * from dim_seller_cid;select * from dim_sku;
 | 22 | 客户RFM数据主题 | 客户RFM数据 | select * from customer_rfm;
 | 23 | 会员数据主题 | 会员成交数据 | select * from pay_buyer_distribute;select * from dim_themonth;
 | 24 | 分销数据主题 | 分销主订单数据 | select * from purchase_dealer_order_detail;
 | 25 | 分销数据主题 | 分销产品明细订单数据 | select * from purchase_dealer_sub_order_detail;select * from dim_fenxiao_product;
 | 26 | 站外流量数据主题 | 搜索引擎流量来源数据 | select * from outside_refer_url_keywords;select * from dim_access_type;select * from dim_search_engine;
 | 27 | 站外流量数据主题 | 站外流量来源数据 | select * from outside_refer_url_source;select * from dim_access_type;
 | 28 | 赤兔数据主题 | 赤兔店铺绩效数据 | select * from chitu_shop_kpi;
 | 29 | 赤兔数据主题 | 赤兔客服绩效数据 | select * from chitu_wangwang_kpi;|



```sql
select * from dim_seller_cid where 1=2;
select * from dim_auction where 1=2;
select * from dim_src_v2 where 1=2;
select * from auction_pc_src_effect_v2 where 1=2;
select * from base_src_effect_base_v2 where 1=2;
select * from base_shop_base where 1=2;
select * from base_visit_platform_base where 1=2;
select * from dim_gmv_platform where 1=2;
select * from base_shop_comment_base where 1=2;
select * from base_src_effect_base where 1=2;
select * from dim_src where 1=2;
select * from shop_wireless_platform_src_v2 where 1=2;
select * from shop_platform_region where 1=2;
select * from dim_region where 1=2;
select * from shop_platform_h where 1=2;
select * from shop_trade_repeat where 1=2;
select * from shop_platform_trade_repeat where 1=2;
select * from chitu_shop_kpi where 1=2;
select * from chitu_wangwang_kpi where 1=2;
select * from purchase_dealer_order_detail where 1=2;
select * from purchase_dealer_sub_order_detail where 1=2;
select * from dim_fenxiao_product where 1=2;
select * from pay_buyer_distribute where 1=2;
select * from dim_themonth where 1=2;
select * from auction_base where 1=2;
select * from auction_trade_repeat where 1=2;
select * from dim_is_trade_repeat where 1=2;
select * from auction_pc_src_effect where 1=2;
select * from auction_dsr_comment where 1=2;
select * from auction_asso where 1=2;
select * from auction_platform_plot_trade where 1=2;
select * from dim_plot_type where 1=2;
select * from auction_keywords where 1=2;
select * from auction_app_query_effect where 1=2;
select * from auction_sku_base where 1=2;
select * from dim_sku_view where 1=2;
select * from dim_sku where 1=2;
select * from auction_platform where 1=2;
select * from shop_order_detail where 1=2;
select * from shop_sub_order_detail where 1=2;
select * from dim_cid where 1=2;
select * from outside_refer_url_keywords where 1=2;
select * from dim_access_type where 1=2;
select * from dim_search_engine where 1=2;
select * from outside_refer_url_source where 1=2;
select * from customer_rfm where 1=2;
```
@芬芳 @李娜
预发布环境问题：
缺失表：
purchase_dealer_order_detail
purchase_dealer_sub_order_detail
shop_wireless_platform_src_v2
dim_sku_view
dim_themonth

影响cube：
店铺无线来源
商品sku数据
会员交易数据
分销产品明细订单数据
分销主订单数据



