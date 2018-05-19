1.fix : 
* controller名稱重複(OK)
* 目錄分頁設定(OK)
* signup 產生user的name應被呈現出來
* login及signup需有返回link(OK)
* 使用after_sign_in_path(OK)


2.新增功能:
* Category產品分類(CRUD,NAME欄位,一對多)(OK)
* 在產品編輯頁須能調整分類(OK)
* 可於分類的show頁面調整產品的分類(OK)

3.新增功能(107/5/19):
* product list頁面，user可對product點選buy按鈕，點選會顯示已放入購物車，(購物車user身分登入才可使用)
* 結帳為在會員首頁(user的show頁面)展示各項單價、數量、總價、一個付錢按鈕(按後產生prompt "已付款"，並將購物車清空，產生購物紀錄)
* 後端product需有數量欄位
* 要有結帳紀錄的table



