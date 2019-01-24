
## Install Jekyll  
1. Download Rubyinstaller from https://rubyinstaller.org/downloads/. Right now, recommend Ruby+Devkit 2.5.X (x64)  
 installer.  
2.Double click to install the downloaded exe.  
3. Download RubyGems https://rubygems.org/pages/download.  
4. unzip it and in cmd, go to the unzipped rubygem folder, run command: ruby setup.rb  
5. go to cmd , use command: gem install jekyll.  
   * if you have problems with SSL connection, you can you to the ~/.gemrc, add below comments. for more details, please check ref[1].  
     :sources:   
      - https://gems.ruby-china.com  
      :ssl_verify_mode: 0  

## Have the first new blog
Till now jekyll is installed, you can build a new blog by default template.
1. in CMD,  command: jekyll new myblog
   it will take some time before complete building.
   myblog is the name of new blog, you can have any name of it.
2. run: cd myblog
3. run: jekyll server  
4. After the jekyll server is running, then go to web browser to run  http:://locahost:4000
5. Now you see you first blog

## Add your fist Markdown file 
All posted file are .markdown files, and they are in <Your blog name>\_posts folder. 
1. In this task, you just go to myblog\_posts, there is file names 2019-01-24-welcome-to-jekyll.markdown, copy it and rename to YYYY-MM-YY-New nameA- New Name B.markdown.  
2. Edit the YYYY-MM-YY-New nameA- New Name B.markdown.
* Layout: Post     /* this markdown file will be shown in the post area
* title:  "My first blog "     /* use double quotes for your first blog page.
3. kill the server by ctr+c, system ask you: close the batching operation?  Choose Y.
4.  Start the jekyll sever again by run command: jekyll server
5. After the server is on, you can see the new title My first blog is listed in your first blog.

For more details, check ref[7]

Tips:
After each updates, you need to stop jekyll server and run again to check the update in web.
While in Mac OS, only use command:  ‘jekyll server --watch’, it will auto test whether there is saving actions. if there is saving, the web will update automatically. (Ref[3])

## References:  
1. https://gems.ruby-china.com/: the new ruby mirror for use.  
2.下载 Jekyll，并使用它在本地搭建一个博客: https://cloud.tencent.com/developer/news/264808  
3. 在Winodws上運作jekyll  https://wcc723.github.io/jekyll/2014/01/13/windows-jekyll-server/  
4. Jekyll 介紹 https://wcc723.github.io/jekyll/2014/01/04/what-is-jekyll/   
5. 更棒的 Jekyll 編寫工具 : https://wcc723.github.io/tools/2015/11/25/better-jekyll-markdown-editor/ 后续的编辑工具，需要查看。   
6. Markdown文件  https://markdown.tw/   
7. Jekyll博客系统初探(持续更新中...) 里面的关于写文章 https://www.jianshu.com/p/558a5d50e077




 
