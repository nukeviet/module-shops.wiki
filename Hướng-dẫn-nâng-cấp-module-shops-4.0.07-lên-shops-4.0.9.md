Bước 1. Backgoup code, CSDL của module shops
Bước 2. Nâng cấp giao diện

**Mở themes/ten-theme/modules/shops/block.cart.tpl**

Tìm
````html
<!--  BEGIN: history -->
````

Thêm lên trên
`<!-- BEGIN: wishlist -->`
`<p class="clearfix">`
	`<a title="{LANG.wishlist_product}" href="{WISHLIST}">{LANG.wishlist_product}</a> (<span id="wishlist_num_id">{NUM_ID}</span>)`
`</p>`
`<!-- END: wishlist -->	`