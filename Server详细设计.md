# 综述
　　服务器利用tornado框架搭建，并根据上述前端页面的设计，将服务器结构划分为五个主要Handler：HomePageHandler、SearchHandler、AllBookLabelHandler、BookHandler、SingleBookLabelHandler。每个Handler对应于一个Web页面，并根据其渲染的页面所需要的数据，调用相应Method获取。每个Method利用数据库API（设计详见”3.3数据库”章节）从数据库中获取相应数据。

端口：8000

## BaseHandler
　　其他Handler的父类。所有Handler均需要判断发起请求的用户是否持有cookie，若cookie为空，则根据当前时间戳分配一个安全cookie。利用父类BaseHandler的get()实现  

### ErrorHandler
　　对非法路径显示404页面  

### root.py
　　包括参数：  
　　quantityOfPopularBook =   
　　sizeOfGetLabelsMethod = 　　　　　　　　　　　　# 热门标签个数  
　　sizeOfGetBooksByLabelMethod =　　　　　　　　　# 某类标签的书本数  
　　LabelCountPerPage =　　　　　　　　　　　　　　　# 标签页中的标签数  
　　searchBookCountPerPage =　　　　　　　　　　　　# 查询结果每页的书本数  
　　allResultCount = 1000000　　　　　　　　　　　　# 所有查询结果数量（足够大，获取所有结果，用于计算总页数）  
　　以及  
　　formatToBookList(books)、  
　　formatToPopularLabelList(bookLabels)、  
　　formatToAllLabelList(labels)三个格式化方法，将类的list转为相应数据的list。  
　　calcPage(total, perPage)计算总页数  

### HomePageHandler
路径：/   
　　get()方法用于渲染主页，渲染内容为热门书籍（书籍链接、书籍名称、书籍图片链接，下同）、推荐书籍、热门标签（标签链接、标签内容，下同）信息。在该方法中，通过调用getPopularBooks (quantityOfPopularBook)、getRecommendedBooks (cookie)、getLabels (page, sizeOfGetLabelsMethod)三个DB helper方法来获取所需数据。  
　　渲染内容：popularBookList, recommendBookList, popularLabelList。  
　　popularBookList：[[id, bookName, bookPicURL],]  
　　recommendBookList：[[id, bookName, bookPicURL],]  
　　popularLabelList：[name,]  
　　书籍链接由id号构成（/book/id），下同  
　　标签链接由name构成(/book-label/name)，下同  
　　post()方法需考虑容错处理。  

### SearchHandler
　　路径：/search-result?searchString=&page=  
　　get()方法用于处理用户提交的搜索表单，并渲染搜索结果页面，渲染内容为热门书籍、热门标签信息。在该方法中，通过调用searchBooks (searchString, page, searchBookCountPerPage)、calcPage()、getLabels ()三个DB helper方法来获取所需数据。  
　　渲染内容：searchResultBookList, popularLabelList, totalPage, curPage, searchString。
　　searchResultBookList：[[id, bookName, bookPicRUL],]  
　　popularLabelList：[name,]  
　　curPage：当前页数  
　　totalPage：总页数  
　　searchString：查找字符串  
　　post()方法需考虑容错处理。  

### AllBookLabelHandler
　　路径： /book-label?page=  
　　get()方法渲染所有分类标签页面，渲染内容为标签信息。在该方法中，通过调用getLabels ()、calcPage()两个DB Helper方法来获取所需数据。  
　　渲染内容：allLabelList, totalPage, curPage。  
　　allLabelList：[name,]  
　　post()方法需考虑容错处理。  
### BookHandler
　　路径： /book/id  
　　get()方法用于渲染详细书籍信息页面，渲染内容为详细信息：书名、书籍图片链接、作者、出版社、豆瓣评分、评分人数、内容简介、作者简介、类似的书籍、中大图书馆借阅页面链接（该信息由爬虫获取后存入数据库，设计详见”3.4豆瓣爬虫”、“3.5图书馆爬虫”章节）、热门标签信息。在该方法中，首先获取get请求url中的书籍id，并调用incBookViewCount (cookie, id)记录用户访问过该书籍页面，为推荐算法提供数据，最后通过调用getBookDetail (id)、getRelevantBooks(id)、getLabels()方法来获取所需数据。  
　　渲染内容：bookName, bookPicURL, author,press, score, scoreNumber, introduction, authorIntro, sysuBookURL, isbn, relatedBookList, popularLabel。  
　　relatedBookList:[[id, bookName, bookPicURL],]   
　　post()方法需考虑容错处理。  

### SingleBookLabelHandler
　　路径： /book-label/name?page=  
　　get()方法渲染某一类书籍页面，渲染内容为某类标签、热门标签。在该方法中，首先获取get请求url中的分类标签，再通过调用calcPage ()、getBooksByLabel (name)、getLabels()DB Helper方法来获取所需数据。  
　　渲染内容：labelBookList, popularLabelList, curPage, totalPage, name。  
　　labelBookList：[[id, bookName, bookPicURL],]  
　　popularLabelList：[name,]  
　　post()方法需考虑容错处理。  

## Class Design

### Book  
　　数据成员：uid、name、imgUrl、isbn、author、press、doubanPoint、doubanRateSum、bookDescription、authorDescription、sysuLibUrl  

### BookLabel 
　　数据成员：name、useCount  

## DB helper Method
### getPopularBooks(quantity=10, )  
　　函数通过调用数据库API并进行相关操作，找出quantity（默认为10）本热门书籍（点击次数最多），返回一个热门书籍列表[[id, bookName, bookPicURL], ]。  
　　id：书籍编号，构成前端中每个书籍的链接（/book/id）  
　　bookName：书籍的名称  
　　bookPicURL：豆瓣书籍图片链接  

### getRecommendedBooks(userToken, )  
　　根据用户cookie值，调用数据库API进行相关操作，根据用户浏览记录利用推荐算法，找出推荐书籍，并返回一个推荐书籍列表[[id，bookName, bookPicURL],]。  

### getLabels(page=0, size=20, order='useCount',)  
　　调用数据库API进行相关操作，返回一个热门（默认方式为点击次数最多）分类标签列表[name,]。  
　　name：分类标签中文  

### searchBooks(word, page, size, )  
　　根据用户提交的表单内容，调用数据库API进行书籍的模糊查询。返回一个书籍列表[[id, bookName, bookPicURL, ]。page表示当前页数，size表示元素数量/每页  

### getBookDetail(bookUid, )
　　根据书籍id值，调用数据库API，返回书本详细信息列表[id,书名,书籍图片链接,isbn,作者,出版社,豆瓣分,评分人数,内容简介,作者简介,中大借阅链接,[[id, bookName, bookPicURL], ] ]。  
　　[[id, bookName],]：类似书籍列表  

### getBooksByLabel(labelName, page, size, order='doubanRateSum',)
　　根据分类标签labelname值，调用数据库API，返回一个该类书籍列表[[id, bookName, bookPicURL], ],默认按豆瓣评分排序。  

### incBookViewCount(userToken, bookUid,)
　　调用数据库API，将cookie、id存入在数据库中，从而记录用户访问书籍。  

### getRelevantBooks(bookUid, )
　　根据书籍id，返回相关书籍列表[[id, bookName, bookPicURL], ]  

### getBookSum()
　　返回所有书籍数量  

### getBookSumOfLabel(labelName)
　　根据标签值，返回该类书籍数量  

### getBookLabels(bookUid, )
　　根据书籍id值，返回书籍类型列表[name,]


