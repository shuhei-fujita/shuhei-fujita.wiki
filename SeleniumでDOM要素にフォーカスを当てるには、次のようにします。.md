Seleniumを使って、DOM要素にフォーカスを当てるには、次のようにします。

Copy code
# Seleniumをインポートします
from selenium import webdriver

# ブラウザを起動します
driver = webdriver.Chrome()

# ページを開きます
driver.get('https://www.example.com')

# DOM要素を取得します
element = driver.find_element_by_id('myInput')

# DOM要素にフォーカスを当てます
element.click()
ここで、find_element_by_idは、IDを使って要素を取得するメソッドです。タグ名やクラス名などを使って要素を取得するには、他のfind_element_*メソッドを使います。

注意点として、このようにして要素にフォーカスを当てると、その要素が最前面に表示されます。また、対象の要素がページ上に存在し、かつ、フォーカスを許可されている必要があります。

以上が、Seleniumを使ってDOM要素にフォーカスを当てる方法です。