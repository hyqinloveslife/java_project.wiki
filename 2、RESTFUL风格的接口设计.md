 〈书本的管理类，负责新增，删除，修改，查询该实体类的信息〉
  同时，定义restful 风格的api

  接口名|      url|           method|
--|:--:|--: 
  增加  |   /booklist     |    put   |
  删除  |   /booklist/123 |    delete|
  修改  |   /booklist/123 |    post  |
  获取  |   /booklist/123 |    get   |
  查询  |   /booklist     |    get   |
<br>
以下是简单的代码示例
```java
 @Autowired
    private BookService bookService;

    @CrossOrigin
    @GetMapping(value = "/booklist")
    public List<Books> getAllBooks(){
        List<Books> booksList = bookService.queryAllBooks();
        return booksList;
    }

    @CrossOrigin
    @GetMapping("/booklist/{id}")
    /**旧版本的写法
    @RequestMapping(value = "/booklist/{id}",method = RequestMethod.GET)
    */
    public Books findBookById(@PathVariable("id") Integer id){
        Books book = bookService.findBookById(id);
        return book;
    }

    @CrossOrigin
    @DeleteMapping("/booklist/{id}")
    public int removeBook(@PathVariable("id") Integer id){
        int res = bookService.removeBookById(id);
        return res;
    }

    /**
     * 在最开始测试restful api的时候，总是接收不到前台传的参数，最终在csdn的社区里看到有人加了 @RequestBody 然后就可以获取到参数了。
     * @param books
     * @param request
     * @param response
     * @return
     */

    @CrossOrigin
    @PostMapping("/booklist")
    /** 老版本的写法
    @RequestMapping(value = "/booklist",method = RequestMethod.POST)
    */
    public int addBooks(@RequestBody Books books, HttpServletRequest request, HttpServletResponse response){
        return  bookService.addBooks(books);

    }
```