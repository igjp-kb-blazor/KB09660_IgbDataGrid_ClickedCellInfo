# IgbDataGrid – クリックされたセルの情報やその行のデータを取得する方法

IgbDataGrid で、クリックされたセルの情報と、そのセルがある行のデータを取得するサンプルです。
IgbDataGrid の選択機能 (セル選択) を有効にして、`CellClicked` イベントの中で、選択されているセル (`IgbCellKey`) から列の情報と行のデータを取得します。

詳しい解説は、KB 記事「[IgbDataGrid – クリックされたセルの情報やその行のデータを取得する方法](https://kb.jp.infragistics.com/?p=9660)」を参照してください。

## ポイント

- [Index.razor](KB9660_IgbDataGrid_ClickedCell_BlazorApp1/Pages/Index.razor): `SelectionMode` を `SingleCell` にした `IgbDataGrid` の `CellClicked` イベントで、`SelectedCells` から選択中のセル (`IgbCellKey`) を取り出し、列名、フィールド名、行のデータ (`Person`)、セルの値を取得して画面に表示します。
- [PeopleDataService.cs](KB9660_IgbDataGrid_ClickedCell_BlazorApp1/Data/PeopleDataService.cs): サンプルのデータを生成するサービスです。

## 実行方法

Visual Studio でソリューション `KB9660_IgbDataGrid_ClickedCell_BlazorApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0 で、NuGet パッケージ `IgniteUI.Blazor` 22.1.76 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
