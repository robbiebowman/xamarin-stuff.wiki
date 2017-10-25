# Welcome to the xamarin-stuff wiki!

## Find & Replace
### Replace public properties with backed auto-properties
Find:

    public *([\w<>_]+) *(\w+) *{ *get; *set; *}

Replace:

    private $1 _$2;\n        public $1 $2\n        {\n            get => _$2;\n            set => SetProperty(ref _$2, value);\n       
 }