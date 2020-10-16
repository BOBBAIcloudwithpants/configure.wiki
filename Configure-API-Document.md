# Index
- Variables
- Constants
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

## File 的默认配置项
```go

var (
	DefaultSeparation = "\n"				// 分隔符，默认为换行符
	DefaultDescriptionIdentity = "#"		// 注释符号，默认为 #
)
```


 
