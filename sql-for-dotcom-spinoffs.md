 select 
      partition_date,
      runa_user_token,
      timestamp,
      search_string,
      refinement_rank,
      refinement_ind,
      no_of_bundles,
      max(case when bundle_slot = 1 then bundle end) as slot_1_bundle,
      max(case when bundle_slot = 2 then bundle end) as slot_2_bundle,
      max(case when bundle_slot = 3 then bundle end) as slot_3_bundle,
      max(case when bundle_slot = 1 then dept_bundle end) as slot_1_bundle_dept,
      max(case when bundle_slot = 2 then dept_bundle end) as slot_2_bundle_dept,
      max(case when bundle_slot = 3 then dept_bundle end) as slot_3_bundle_dept,
      max(case when bundle_slot = 1 then pdt_desc_bundle end) as slot_1_bundle_pdt_desc,
      max(case when bundle_slot = 2 then pdt_desc_bundle end) as slot_2_bundle_pdt_desc,
      max(case when bundle_slot = 3 then pdt_desc_bundle end) as slot_3_bundle_pdt_desc
 from
 
(
select 
A.partition_date,  
A.runa_user_token,
A.timestamp,
A.base_sku,
A.rec_sku,
A.bundle,
A.bundle_slot,
A.search_string,  
base_sku_pdt.pdt_web_dept_dscr base_dept_desc,
base_sku_pdt.pdt_dscr base_pdt_desc,
rec_sku_pdt.pdt_web_dept_dscr rec_dept_desc,
rec_sku_pdt.pdt_dscr rec_pdt_desc,
Array(base_sku_pdt.pdt_web_dept_dscr,rec_sku_pdt.pdt_web_dept_dscr) as dept_bundle,
Array(base_sku_pdt.pdt_dscr ,rec_sku_pdt.pdt_dscr) as pdt_desc_bundle,
rank()over(partition by runa_user_token,search_string order by timestamp asc) as refinement_rank,
case when rank()over(partition by runa_user_token,search_string order by timestamp asc) = 1 then 'N' 
else 'Y'end as refinement_ind,
count(*) over(partition by runa_user_token,search_string,rank()over(partition by runa_user_token,search_string order by timestamp asc) order by timestamp asc) as no_of_bundles
from
(
 select
 runa_user_token,
  partition_date,
 timestamp,
  spinoff_id.products[0].sku as base_sku,
  spinoff_id.products[1].sku as rec_sku, 
  Array(spinoff_id.products[0].sku,spinoff_id.products[1].sku) bundle,
case when spinoff_id.products[0].sku = data.request.products_on_current_page[0].sku then 1
     when spinoff_id.products[0].sku = data.request.products_on_current_page[1].sku then 2
     when spinoff_id.products[0].sku = data.request.products_on_current_page[2].sku then 3
     else 0
 end as bundle_slot,
 data.request.page.search_string
 from melrose.spinoff_v2 
   LATERAL VIEW explode(data.model_response[0].spinoffs) spinoffs AS spinoff_id
   where partition_date not in( '2015-10-04' , '2015-09-28') 
   and hog_page_type = 'SEARCH_RESULTS'
   and event_type = 'spinoff'
   and data.model_response[0].scheme = 'SEARCH_INLINE'
 --   and runa_user_token = 'ffffb9cb-5466-4027-aa41-34ea4e00a180'
   )A 
  
  LEFT JOIN csrwbr.usr_dat_sbd_pdt base_sku_pdt
  on A.base_sku = base_sku_pdt.pdt_shrt_nmb
  LEFT JOIN csrwbr.usr_dat_sbd_pdt rec_sku_pdt
  ON A.rec_sku = rec_sku_pdt.pdt_shrt_nmb
 ) B
 group by 
 partition_date,
 runa_user_token,
      timestamp,
      search_string,
      refinement_rank,
      refinement_ind,
      no_of_bundles
  ; 