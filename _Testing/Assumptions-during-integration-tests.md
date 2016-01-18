## Magento tables assumptions

1. After tests on `V_FREE_ORDER_ACCOUNT` table, we assume that its column named **order_increment_id** 
have an incremental behaviour and for this reason we put this inside the `raw-usr-mgt-group-incrementing.propereties`.

2. After tests on `V_INVOICE_ACCOUNT` table, we assume that its column named **order_increment_id** 
have an incremental behaviour and for this reason we put this inside the `raw-usr-mgt-group-incrementing.propereties`.

3. After tests on `V_PRODUCT_ACCOUNT` table, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.

4. After tests on `export_atlas_activation` and `v_bi_activation` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.

5. After tests on `export_atlas_blacklist` and `v_bi_blacklist` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.

6. After tests on `export_atlas_coupon` and `v_bi_coupon` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

7. After tests on `export_atlas_coupon_rule` and `v_bi_coupon_rule` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

8. After tests on `export_atlas_creditmemo` and `v_bi_creditmemo` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

9. After tests on `export_atlas_customer` and `v_bi_customer` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

10. After tests on `export_atlas_customer_address` and `v_bi_customer_address` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

11. After tests on `export_atlas_invoice` and `v_bi_invoice` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

12. After tests on `export_atlas_logistic` and `v_bi_logistic` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

13. After tests on `export_atlas_order` and `v_bi_order` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

14. After tests on `export_atlas_order_item` and `v_bi_order_item` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

15. After tests on `export_atlas_product` and `v_bi_product` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

16. After tests on `export_atlas_product_promotion` and `v_bi_product_promotion` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

17. After tests on `export_atlas_promotion_discount` and `v_bi_promotion_discount` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entity_id** (with incremental behaviour) for detecting changes on same rows.

18. After tests on `export_atlas_store` and `v_bi_store` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **store_id** (with incremental behaviour) for detecting changes on same rows.

19. After tests on `export_atlas_store_group` and `v_bi_store_group` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **group_id** (with incremental behaviour) for detecting changes on same rows.

20. After tests on `export_atlas_subscription` and `v_bi_subscription` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entityId** (with incremental behaviour) for detecting changes on same rows.

21. After tests on `export_atlas_subscription_history` and `v_bi_subscription_history` tables, we assume that its column named **updated_at** 
have an timestamp behaviour and for this reason we put this inside the `raw-usr-mgt-group-timestamp.propereties`.
We prefer to use **updated_at** instead of **entityId** (with incremental behaviour) for detecting changes on same rows.