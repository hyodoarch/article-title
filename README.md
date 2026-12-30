# @quartz-community/article-title

> **移転のお知らせ / Development has moved**
>
> [article-title の開発・保守先](https://github.com/hyodoarch/Quartz5Plugins/tree/main/plugins/article-title) ・ [導入方法と設定例](https://github.com/hyodoarch/Quartz5Plugins/blob/main/docs/plugins/article-title.md)
>
> 今後の更新は [hyodoarch/Quartz5Plugins](https://github.com/hyodoarch/Quartz5Plugins) で行います。既存の設定は表示位置やオプションを残し、取得元を変更してください。以下は移転前の記録です。
>
> For updates, use the plugin linked above. This repository preserves the earlier code and history.

Renders the article title from frontmatter as an h1 heading.

## Installation

```bash
npx quartz plugin add github:quartz-community/article-title
```

## Usage

```yaml title="quartz.config.yaml"
plugins:
  - source: github:quartz-community/article-title
    enabled: true
    layout:
      position: beforeBody
      priority: 10
```

## Configuration

This plugin has no configuration options.

## Documentation

See the [Quartz documentation](https://quartz.jzhao.xyz/plugins/ArticleTitle) for more information.

## License

MIT
