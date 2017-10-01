from version [v0.1.3](https://github.com/hanahiroAze/senju_kan_non/releases/tag/v0.1.3), you can set
default setting for output 
```
SenjuKanNon.config.file_output = false # if true, senju_kan_non will output created patterns following settings below
SenjuKanNon.config.file_output_path = "test/senju_kan_non/" # file will be output on this path
SenjuKanNon.config.file_output_extension = "txt" # file type extention is text on default
SenjuKanNon.config.use_file = false # enable using exsisting files
```

if you want to change settings, please create `config/initializers/senju_kan_non.rb` and overwrite settings like below
```
# config/initializers/senju_kan_non.rb
if defined?(SenjuKanNon)
  SenjuKanNon.config.file_output = true
end
```