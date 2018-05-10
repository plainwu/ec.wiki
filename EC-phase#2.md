1.fix : 
* controller名稱重複
* 目錄分頁設定
* signup 產生user的name應被呈現出來
def configure_sign_in_params 
devise_parameter_sanitizer.permit(:sign_in, keys: [:attribute])
* login及signup需有返回link
* 使用after_sign_in_path

2.新增功能:
* Category產品分類(CRUD,NAME欄位,一對多)
* 在產品編輯頁須能調整分類
* 可於分類的show頁面調整產品的分類