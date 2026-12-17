# XamDataGridのサンプル

XamDataGrid に、ViewModel の `ObservableCollection` をバインドして表示する基本的なサンプルです。
`Person` のコレクションを `DataSource` にバインドするだけで、列が自動的に生成されます。

詳しい解説は、KB 記事「[XamDataGridのサンプル](https://kb.jp.infragistics.com/?p=6408)」を参照してください。

## ポイント

- [MainWindow.xaml](KB6408-SampleApp1/MainWindow.xaml): `XamDataGrid` の `DataSource` を ViewModel の `People` にバインドしています。
- [MainWindowViewModel.cs](KB6408-SampleApp1/MainWindowViewModel.cs): サンプルデータを持つ `People` コレクションです。
- [Model/Person.cs](KB6408-SampleApp1/Model/Person.cs): 表示するデータのクラスです。

## 実行方法

Visual Studio でソリューション `KB6408-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.8 で、Infragistics WPF 20.2 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
