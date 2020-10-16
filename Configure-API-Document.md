# Index
- [Variables](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#variables)
- [func Watch(filename string, listenFunc ListenFunc) (configure *File, err error)](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#func-watch)
- [Option](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#option)
- [Watcher](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#watcher)

- [File](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#file)
  - [func (f *File) Parse() error](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#func-parse)
  - [func (f *File) SetContent(content string)](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#func-setcontent)
  - [func (f *File) Section(name string) (s *Section)](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#func-section)
  - [func (f *File) Filename() string](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#func-filename)

- [Section](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#section)
  - func (s *Section)Name() string
  - func (s *Section)AppendInFile(f *File)
  - func (s *Section) Key(name string) (item *Item)
  - func NewSection(name string, content []string, f *File) (s *Section, e error)

- [Item](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#item)
  - func newItem(section *Section, name string, val string, desp string) *Item
  - func (t *Item) Val() string
  - func (t *Item) Name() string
  - func (t *Item) Description() string
  - func (t *Item) SetSection(s *Section)
  - func NewItem(section *Section, s string, description string) *Item

# Variables
变量为一些自定义的异常，默认配置选项和用于解析文本的正则表达式。

1. File 的默认配置项
```go

var (
	DefaultSeparation = "\n"			// 分隔符，默认为换行符
	DefaultDescriptionIdentity = "#"		// 注释符号，默认为 #
)
```

2. 解析 Section 名字的正则表达式
```go
var (
	SectionExp = "\\[[a-zA-Z0-9]*\\]"
)
```

3. 解析 Description 和键值等式的变量
```go
var (
	Description = "# .*"
	Equation = ".* = .*"
)
```

# func Watch
Watch 是 configure包提供给用户的最主要的接口，这个接口提供了配置文件解析，监听等全部功能。
```go
func Watch(filename string, listenFunc ListenFunc) (configure *File, err error)
```
listenFunc 是用户自定义的修改后的事件，其定义如下:
```go
type ListenFunc func(string)
```

# Option
Option 是解析配置文件时的一些设置选项的结构定义。其中包含了配置文件的切割符号，以及用于标识注释的符号，定义如下:
```go
type Option struct {

	// 如何切割给定的配置文件，默认为按行
	Separation string

	// 用于标识注释的符号
	DescriptionIdentity string
}
```

# Watcher
Watcher 是用于接收用户传入的文件路径，listenFunc, 并根据这些参数来解析配置文件，监听配置文件。Watcher的定义如下:
```go
type Watcher struct {
	Done chan bool				// 子进程是否已经完成的管道
	listen ListenFunc			// 配置文件发生改变时
	File *File				// 存储 Watcher 监听的文件的相关信息和解析器
}
```

# File
File 是存放用户的配置文件相关信息(如Reader)，解析时的设置，以及解析后的结果，同时提供了能够访问解析得到的结果的区域，键值等方法。
File 的定义如下:
```go
// 配置文件的结构体
type File struct {
	file *os.File			// 读取的配置文件的 reader
	sections []*Section	    // 配置文件中包含的 section
	parser *Parser			// 用于解析配置文件的 parser
}
```

### func Parse
```go
func (f * File) Parse() error
```
Parse的作用是根据parser中的内容解析配置文件，解析出得结果会放在 sections 中

### func SetContent
```go
func (f * File) SetContent(content string) 
```
SetContent 的作用是设置 parser 中的内容为content，以便之后进行解析

### func Section
```go
func (f *File) Section(name string) (s *Section)
```
Section 会根据name查找名字为 name 的区域s，如果没有找到则返回nil

#### func Filename
```go
func (f *File) Filename() string
```
Filename 获取当前读取的配置文件的文件路径



 
