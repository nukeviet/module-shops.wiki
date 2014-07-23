Bước 1. Backgoup code, CSDL của module shops
Bước 2. Nâng cấp giao diện

**Mở themes/ten-theme/modules/shops/block.cart.tpl**

Tìm
```html
<!--  BEGIN: history -->
```

Thêm lên trên
```html
<!-- BEGIN: wishlist -->
<p class="clearfix">
	<a title="{LANG.wishlist_product}" href="{WISHLIST}">{LANG.wishlist_product}</a> (<span id="wishlist_num_id">{NUM_ID}</span>)
</p>
<!-- END: wishlist -->	
```

**Mở themes/ten-theme/modules/shops/block.search.tpl**

Tìm và xóa
```html
<div class="form-group">
	<label>{LANG.detail_source}</label>
	<select name="sourceid" id="sourceid" class="form-control input-sm">
		<option value="0"></option>
		<!-- BEGIN: loopsource -->
		<option {ROW.selected} value="{ROW.sourceid}">{ROW.title}</option>
		<!-- END: loopsource -->
	</select>
</div>
```

**Copy themes/default/modules/shops/block.filter_product.tpl sang theme đang dùng với đường dẫn tương ứng**

**Mở themes/ten-theme/modules/shops/cart.tpl**

Tìm và xóa
```html
({unit_config})
```

Tìm
```html
<td><a title="{title_pro}" href="{link_pro}">{title_pro}</a></td>
```

Thay bằng
```html
<td>
	<a title="{title_pro}" href="{link_pro}">{title_pro}</a>
	<!-- BEGIN: display_group -->
	<p>
		<!-- BEGIN: group -->
		<span style="margin-right: 10px"><span class="text-muted">{group}</span></span>
		<!-- END: group -->
	</p>
	<!-- END: display_group -->
</td>
```

Tìm
```html
<td class="money text-right"><strong>{product_price}</strong></td>
```

Thay bằng
```html
<td class="money text-right"><strong>{PRICE.sale_format} {PRICE.unit}</strong></td>
```

**Copy themes/default/modules/shops/compare.tpl sang theme đang dùng với đường dẫn tương ứng (ghi đè)**

**Mở themes/ten-theme/modules/shops/detail.tpl**

Tìm 
```html
<a href="{SRC_PRO_LAGE}" title="{TITLE}" rel="shadowbox">
```

Thay bằng
```html
<a href="{SRC_PRO_LAGE}" title="{TITLE}" <!-- BEGIN: shadowbox -->rel="shadowbox"<!-- END: shadowbox -->>
```

Tìm
```html
<!-- BEGIN: price -->
<li><p>
	{LANG.detail_pro_price}: <span class="{class_money}">{product_price} {money_unit}</span>
	<!-- BEGIN: discounts -->
	<span class="money">{product_discounts} {money_unit}</span>
	<!-- END: discounts -->
	/ 1 {pro_unit}
</p></li>
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
<li><p>
	{LANG.detail_pro_price}:
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span> 
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	<span class="money">{product_discounts} {money_unit}</span>
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
</p></li>
<!-- END: price -->
```

Tìm và xóa
```html
<!-- BEGIN: source -->
<li><strong>{LANG.detail_source}:</strong> <a href="{link_source}" title="{LANG.detail_source_search}">{source}</a></li>
<!-- END: source -->
```

Tìm
```html
<!-- END: hometext -->
```

Thêm xuống dưới
```html
<!-- BEGIN: custom -->
	<!-- BEGIN: loop -->
	<li><p><strong>{custom.lang}:</strong> {custom.title}</p></li>
	<!-- END: loop -->
<!-- END: custom -->

<!-- BEGIN: custom_lang -->
	<!-- BEGIN: loop -->
	<li><p><strong>{custom_lang.lang}:</strong> {custom_lang.title}</p></li>
	<!-- END: loop -->
<!-- END: custom_lang -->
```

Tìm và xóa
```html
<!-- BEGIN: address -->
<li>
	<strong>{LANG.detail_product_address}:</strong> {address}
</li>
<!-- END: address -->

<!-- BEGIN: note -->
<li>
	<strong>{LANG.cart_note}:</strong> {note}
</li>
<!-- END: note -->
```

Tìm
```html
<div id="ratedata">
```

Thêm lên trên
```html
<div class="row">
<!-- BEGIN: group -->
	<!-- BEGIN: items -->
	<div class="col-md-6">
	{GROUP}
	</div>
	<!-- END: items -->
<!-- END: group -->
</div>

<div class="clearfix">&nbsp;</div>
```

Tìm
```html
<button class="btn btn-default btn-sm disabled">{LANG.detail_share}:</button>
```

Thêm xuống dưới
```html
<!-- BEGIN: allowed_print -->
<a rel="nofollow" href="{LINK_PRINT}" class="btn btn-default btn-sm" title="Print" id="click_print">
	<em class="fa fa-print fa-lg fb">&nbsp;</em>
</a>
<!-- END: allowed_print -->
```

Tìm
```html
<span class="pull-left" style="margin: 6px 6px 0">{LANG.title_order}:</span>
```

Thay bằng
```html
<span class="pull-left text-muted" style="margin: 6px 20px 0">{LANG.product_number}: <strong>{PRODUCT_NUMBER}</strong> {pro_unit}</span>
```

Tìm
```html
<!-- END: order -->
```

Thêm xuống dưới
```html
<!-- BEGIN: product_empty -->
<div class="pull-right" style="margin-top: 6px">
	<button class="btn btn-danger disabled">{LANG.product_empty}</button>
</div>
<!-- END: product_empty -->
```

Tìm
```html
<nav>
	<ul>
		<li><a href="#section-1"><em class="fa fa-bars">&nbsp;</em><span>{LANG.product_detail}</span></a></li>
		<li><a href="#section-2"><em class="fa fa-picture-o">&nbsp;</em><span>{LANG.add_otherimage}</span></a></li>
		<!-- BEGIN: comment_tab -->
		<li><a href="#section-3"><em class="fa fa-comments-o">&nbsp;</em><span>{LANG.detail_comments}</span></a></li>
		<!-- END: comment_tab -->
	</ul>
</nav>
```

Thay bằng
```html
<nav>
	<ul>
		<li><a href="#section-1"><em class="fa fa-bars">&nbsp;</em><span>{LANG.product_detail}</span></a></li>
		
		<!-- BEGIN: discount_title -->
		<li><a href="#section-4"><em class="fa fa-picture-o">&nbsp;</em><span>{LANG.discount_detail}</span></a></li>
		<!-- END: discount_title -->
		
		<!-- BEGIN: othersimg_title -->
		<li><a href="#section-2"><em class="fa fa-picture-o">&nbsp;</em><span>{LANG.add_otherimage}</span></a></li>
		<!-- END: othersimg_title -->
		
		<!-- BEGIN: comment_tab -->
		<li><a href="#section-3"><em class="fa fa-comments-o">&nbsp;</em><span>{LANG.detail_comments}</span></a></li>
		<!-- END: comment_tab -->
	</ul>
</nav>
```

Tìm
```html
<div class="content">
	<section id="section-1">{DETAIL}</section>
	<section id="section-2">
		<!-- BEGIN: othersimg -->
		<div class="col-xs-6 col-md-3">
			<a href="{IMG_SRC_OTHER}" class="thumbnail" rel="shadowbox[miss]"><img src="{IMG_SRC_OTHER}" style="max-height: 100px" /></a>
		</div>
		<!-- END: othersimg -->
		<div class="clear">&nbsp;</div>

		<!-- BEGIN: no_otherimage -->
		{LANG.detail_no_otherimage}
		<!-- END: no_otherimage -->
	</section>
	<!-- BEGIN: comment -->
	<section id="section-3">
		<iframe src="{NV_COMM_URL}" onload = "nv_setIframeHeight( this.id )" id="fcomment" style="width: 100%; min-height: 300px; max-height: 1000px"></iframe>
	</section>
	<!-- END: comment -->
</div>
```

Thay bằng
```html
<div class="content">
	<section id="section-1">{DETAIL}</section>
	
	<!-- BEGIN: discount_content -->
	<section id="section-4">
		<h3>{DISCOUNT.title}</h3>
		<p>{DISCOUNT.begin_time}{DISCOUNT.end_time}, {DISCOUNT.text}</p>
		<ul>
			<!-- BEGIN: items -->
			<li>{ITEMS}</li>
			<!-- END: items -->
		</ul>
	</section>
	<!-- END: discount_content -->
	
	<!-- BEGIN: othersimg -->
	<section id="section-2">
		<!-- BEGIN: loop -->
		<div class="col-xs-6 col-md-3">
			<a href="{IMG_SRC_OTHER}" class="thumbnail" rel="shadowbox[miss]"><img src="{IMG_SRC_OTHER}" style="max-height: 100px" /></a>
		</div>
		<!-- END: loop -->
		<div class="clear">&nbsp;</div>
	</section>
	<!-- END: othersimg -->
	<!-- BEGIN: comment -->
	<section id="section-3">
		<iframe src="{NV_COMM_URL}" onload = "nv_setIframeHeight( this.id )" id="fcomment" style="width: 100%; min-height: 300px; max-height: 1000px"></iframe>
	</section>
	<!-- END: comment -->
</div>
```

**Mở themes/ten-theme/modules/shops/email_new_order.tpl**

Tìm
```html
<p>
	&nbsp;
</p>
```

Thay bằng
```html
<p>{LANG.order_email_review}</p>
```

**Mở themes/ten-theme/modules/shops/main_procate.tpl**

Tìm
```html
<div class="caption text-center">
```

Thêm lên trên
```html
<div class="info_pro">
	<!-- BEGIN: new -->
	<span class="label label-success newday">{LANG.newday}</span>
	<!-- END: new -->
	<!-- BEGIN: discounts -->
	<span class="label label-danger">-{PRICE.discount_percent}%</span>
	<!-- END: discounts -->
</div>
```

Tìm
```html
<!-- BEGIN: price -->
<p class="price">
	<span class="{class_money}">{product_price} {money_unit}</span>
	<!-- BEGIN: discounts -->
	<br />
	<span class="money">{product_discounts} {money_unit}</span>
	<!-- END: discounts -->
</p>
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
<p class="price">
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span>
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
</p>
<!-- END: price -->
```

Tìm
```html
 <a href="{LINK}" title="{TITLE}" ><button type="button" class="btn btn-primary btn-xs">{LANG.detail_product}</button></a>
```

Thay bằng
```html
<!-- BEGIN: product_empty -->
<button class="btn btn-danger disabled btn-xs">{LANG.product_empty}</button>
<!-- END: product_empty -->

<!-- BEGIN: wishlist -->
<a href="javascript:void(0)" title="{TITLE}" ><button type="button" onclick="wishlist({ID}, this)" class="btn btn-primary btn-xs <!-- BEGIN: disabled -->disabled<!-- END: disabled -->">{LANG.wishlist}</button></a>
<!-- END: wishlist -->
```

Tìm
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
    $(document).ready(function() {$("[data-rel='tooltip']").tooltip();});
</script>
<!-- END: tooltip_js -->
```

Thay bằng
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
	$(document).ready(function() {$("[data-rel='tooltip']").tooltip({
		placement: "bottom",
		html: true,
		title: function(){return '<p class="text-justify">' + $(this).data('content') + '</p><div class="clearfix"></div>';}
	});});
</script>
<!-- END: tooltip_js -->
```

**Mở themes/ten-theme/modules/shops/main_product.tpl**

Tìm
```html
<div class="caption text-center">
```

Thêm lên trên
```html
<div class="info_pro">
	<!-- BEGIN: new -->
	<span class="label label-success newday">{LANG.newday}</span>
	<!-- END: new -->
	<!-- BEGIN: discounts -->
	<span class="label label-danger">-{PRICE.discount_percent}%</span>
	<!-- END: discounts -->
</div>
```

Tìm
```html
<!-- BEGIN: price -->
<p class="price">
	<span class="{class_money}">{product_price} {money_unit}</span>
	<!-- BEGIN: discounts -->
	<br />
	<span class="money">{product_discounts} {money_unit}</span>
	<!-- END: discounts -->
</p>
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
<p class="price">
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span>
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
</p>
<!-- END: price -->
```

Tìm
```html
<a href="{LINK}" title="{TITLE}" ><button type="button" class="btn btn-primary btn-xs">{LANG.detail_product}</button></a>
```

Thay bằng
```html
<!-- BEGIN: product_empty -->
<button class="btn btn-danger disabled btn-xs">{LANG.product_empty}</button>
<!-- END: product_empty →

<!-- BEGIN: wishlist -->
<a href="javascript:void(0)" title="{TITLE}" ><button type="button" onclick="wishlist({ID}, this)" class="btn btn-primary btn-xs <!-- BEGIN: disabled -->disabled<!-- END: disabled -->">{LANG.wishlist}</button></a>
<!-- END: wishlist -->
```

Tìm
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
    $(document).ready(function() {$("[data-rel='tooltip']").tooltip();});
</script>
<!-- END: tooltip_js -->
```

Thay bằng
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
	$(document).ready(function() {$("[data-rel='tooltip']").tooltip({
		placement: "bottom",
		html: true,
		title: function(){return '<p class="text-justify">' + $(this).data('content') + '</p><div class="clearfix"></div>';}
	});});
</script>
<!-- END: tooltip_js -->
```

**Mở themes/ten-theme/modules/shops/order.tpl**

Tìm
```html
<td><a title="{title_pro}" href="{link_pro}">{title_pro}</a></td>
```

Thay bằng
```html
<td>
	<a title="{title_pro}" href="{link_pro}">{title_pro}</a>
	<!-- BEGIN: display_group -->
		<p>
		<!-- BEGIN: group -->
		<span class="text-muted" style="margin-right: 10px">{group}</span>
		<!-- END: group -->
		</p>
	<!-- END: display_group -->
</td>
```

Tìm
```html
<!-- BEGIN: price2 -->
<td class="money" align="right"><strong>{product_price}</strong></td>
<!-- END: price2 -->
```

Thay bằng
```html
<td class="money" align="right"><strong>{PRICE.sale_format}</strong></td>
```

**Mở themes/ten-theme/modules/shops/payment.tpl**

Tìm
```html
<td><a title="{product_name}" href="{link_pro}">{product_name}</a></td>
```

Thay bằng
```html
<td>
	<a title="{product_name}" href="{link_pro}">{product_name}</a>
	<!-- BEGIN: display_group -->
	<p>
		<!-- BEGIN: group -->
		<span class="text-muted" style="margin-right: 10px">{group}</span>
		<!-- END: group -->
	</p>
	<!-- END: display_group -->
</td>
```

Tìm
```html
<div class="alert alert-info">
	{intro_pay}
</div>
```

Thay bằng
```html
<div class="panel panel-default">
	<div class="panel-body">
		{intro_pay}
	</div>
</div>
```

**Copy themes/default/modules/shops/print_pro.tpl sang theme đang dùng với đường dẫn tương ứng (ghi đè)**

**Mở themes/ten-theme/modules/shops/search_all.tpl**

Tìm và xóa
```html
<div class="col-xs-6">
	<select name="sourceid" id="sourceid1" class="form-control">
		<option value="0">{LANG.source_title}</option>
		<!-- BEGIN: loopsource -->
		<option {ROW.selected} value="{ROW.sourceid}">{ROW.title}</option>
		<!-- END: loopsource -->
	</select>
</div>
```

Tìm
```html
<div class="caption text-center">
```

Thêm lên trên
```html
<div class="info_pro">
	<!-- BEGIN: newday -->
	<span class="label label-success newday">{LANG.newday}</span>
	<!-- END: newday -->
	<!-- BEGIN: discounts -->
	<span class="label label-danger">-{PRICE.discount_percent}%</span>
	<!-- END: discounts -->
</div>
```

Tìm
```html
<!-- BEGIN: price -->
<p class="price">
	<span class="{class_money}">{product_price} {money_unit}</span>
	<!-- BEGIN: discounts -->
	<br />
	<span class="money">{product_discounts} {money_unit}</span>
	<!-- END: discounts -->
</p>
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
<p class="price">
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span>
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
</p>
<!-- END: price -->
```

Tìm
```html
<a href="{LINK}" title="{TITLE}" ><button type="button" class="btn btn-primary btn-xs">{LANG.detail_product}</button></a>
```

Thay bằng
```html
<!-- BEGIN: product_empty -->
<button class="btn btn-danger disabled btn-xs">{LANG.product_empty}</button>
<!-- END: product_empty -->

<!-- BEGIN: wishlist -->
<a href="javascript:void(0)" title="{TITLE}" ><button type="button" onclick="wishlist({ID}, this)" class="btn btn-primary btn-xs <!-- BEGIN: disabled -->disabled<!-- END: disabled -->">{LANG.wishlist}</button></a>
<!-- END: wishlist -->
```

Tìm
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
    $(document).ready(function() {$("[data-rel='tooltip']").tooltip();});
</script>
<!-- END: tooltip_js -->
```

Thay bằng
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
	$(document).ready(function() {$("[data-rel='tooltip']").tooltip({
		placement: "bottom",
		html: true,
		title: function(){return '<p class="text-justify">' + $(this).data('content') + '</p><div class="clearfix"></div>';}
	});});
</script>
<!-- END: tooltip_js -->
```

**Mở themes/ten-theme/modules/shops/view_gird.tpl**

Tìm
```html
<h1>{CAT_NAME}</h1>
```

Thêm bên dưới
```html
<!-- BEGIN: image -->
<img src="{IMAGE}" class="img-responsive" alt="{CAT_NAME}">
<!-- END: image -->
```

Tìm
```html
<div class="caption text-center">
```

Thêm bên trên
```html
<div class="info_pro">
	<!-- BEGIN: new -->
	<span class="label label-success newday">{LANG.newday}</span>
	<!-- END: new -->
	<!-- BEGIN: discounts -->
	<span class="label label-danger">-{PRICE.discount_percent}%</span>
	<!-- END: discounts -->
</div>
```

Tìm
```html
<!-- BEGIN: price -->
<p class="price">
	<span class="{class_money}">{product_price} {money_unit}</span>
	<!-- BEGIN: discounts -->
	<br />
	<span class="money">{product_discounts} {money_unit}</span>
	<!-- END: discounts -->
</p>
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
<p class="price">
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span>
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
</p>
<!-- END: price -->
```

Tìm
```html
<a href="{link_pro}" title="{title_pro}" ><button type="button" class="btn btn-primary btn-xs">{LANG.detail_product}</button></a>
```

Thay bằng
```html
<!-- BEGIN: product_empty -->
<button class="btn btn-danger disabled btn-xs">{LANG.product_empty}</button>
<!-- END: product_empty -->

<!-- BEGIN: wishlist -->
<a href="javascript:void(0)" title="{title_pro}" ><button type="button" onclick="wishlist({id}, this)" class="btn btn-primary btn-xs <!-- BEGIN: disabled -->disabled<!-- END: disabled -->">{LANG.wishlist}</button></a>
<!-- END: wishlist -->
```

Tìm
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
    $(document).ready(function() {$("[data-rel='tooltip']").tooltip();});
</script>
<!-- END: tooltip_js -->
```

Thay bằng
```html
<!-- BEGIN: tooltip_js -->
<script type="text/javascript">
	$(document).ready(function() {$("[data-rel='tooltip']").tooltip({
		placement: "bottom",
		html: true,
		title: function(){return '<p class="text-justify">' + $(this).data('content') + '</p><div class="clearfix"></div>';}
	});});
</script>
<!-- END: tooltip_js -->
```

**Mở themes/ten-theme/modules/shops/view_list.tpl**

Tìm
```html
<h1>{CAT_NAME}</h1>
```

Thêm bên dưới
```html
<!-- BEGIN: image -->
<img src="{IMAGE}" class="img-responsive" alt="{CAT_NAME}">
<!-- END: image -->
```

Tìm
```html
<strong><a title="{title_pro}" href="{link_pro}">{title_pro}</a></strong>
```

Thêm bên dưới
```html
<!-- BEGIN: new -->
<span class="label label-success">{LANG.newday}</span>
<!-- END: new -->
```

Tìm
```html
<!-- BEGIN: price -->
{LANG.title_price} : <strong class="{class_money}">{product_price} {money_unit}</strong>
<!-- BEGIN: discounts -->
&nbsp; <span class="money">{product_discounts} {money_unit}</span>
<!-- END: discounts -->
<br />
<!-- END: price -->
```

Thay bằng
```html
<!-- BEGIN: price -->
	{LANG.title_price} : 
	<!-- BEGIN: discounts -->
	<span class="money">{PRICE.sale_format} {PRICE.unit}</span>
	<span class="discounts_money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: discounts -->
	
	<!-- BEGIN: no_discounts -->
	<span class="money">{PRICE.price_format} {PRICE.unit}</span>
	<!-- END: no_discounts -->
<!-- END: price -->
```

Tìm
```html
<!-- END: contact -->
```

Thêm bên dưới
```html
<!-- BEGIN: discounts -->
(-{PRICE.discount_percent}%)
<!-- END: discounts -->
```

Tìm
```html
<a href="{link_pro}" title="{title_pro}"><button class="btn btn-primary btn-xs">{LANG.detail_product}</button></a>
```

Thay bằng
```html
<!-- BEGIN: product_empty -->
<button class="btn btn-danger disabled btn-xs">{LANG.product_empty}</button>
<!-- END: product_empty -->

<!-- BEGIN: wishlist -->
<a href="javascript:void(0)" title="{title_pro}" ><button type="button" onclick="wishlist({id}, this)" class="btn btn-primary btn-xs <!-- BEGIN: disabled -->disabled<!-- END: disabled -->">{LANG.wishlist}</button></a>
<!-- END: wishlist -->
```

**Copy themes/default/modules/shops/wishlist.tpl sang theme đang sử dụng với đường dẫn tương ứng.**