# Index
- [Variables](https://github.com/BOBBAIcloudwithpants/configure/wiki/Configure-API-Document#variables)
- func Watch(filename string) (configure *File, err error)
- Option
  - func newOption() Option
- Watcher
  - type ListenFunc func(string)
  - func defaultListen(filepath string)
  - func NewWatcher(done chan bool, f *File) *Watcher
  - func (w *Watcher) Watch()
  - func Read(f string) (string, error)
  - func watchFile(filePath string) error
- File
  - func newFile(file *os.File, content string) *File
  - func newFileWithOpt(file *os.File, content string, option Option) *File
  - func (f *File) Parse() error
  - func (f *File) SetContent(content string)
  - func (f *File) section(name string) (s *Section,e error)
  - func (f *File) Section(name string) (s *Section)
  - func (f *File) Filename() string
- Section
  - func newSection(name string,  f *File) *Section
  - func (s *Section)appendItem(item *Item)
  - func (s *Section)Name() string
  - func (s *Section)AppendInFile(f *File)
  - func (s *Section) key(name string) (item *Item, err error)
  - func (s *Section) Key(name string) (item *Item)
  - func NewSection(name string, content []string, f *File) (s *Section, e error)
- Item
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
	DefaultSeparation = "\n"				// 分隔符，默认为换行符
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
func Watch(filename string) (configure *File, err error)
```
 
