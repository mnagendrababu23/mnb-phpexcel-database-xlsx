# MNB PHPExcel Database XLSX

Optional integration package for importing very large XLSX worksheets into PDO databases without loading the full worksheet into memory.
## MNB PHPExcel Assistant

Generate MNB PHPExcel code using our dedicated ChatGPT assistant:

[Open MNB PHPExcel AI Assistant](https://chatgpt.com/g/g-6a6e31d80350819194b68853d41c1561-mnb-phpexcel-assistant)
```bash
composer require mnb/mnb-phpexcel-database-xlsx:^2.0
```

This package intentionally combines three independent modules:

- `mnb/mnb-phpexcel-xlsx` for native XLSX streaming
- `mnb/mnb-phpexcel-database` for validation and PDO insertion
- `mnb/mnb-phpexcel-core` for shared contracts and row processing

## Direct API

```php
use Mnb\PHPExcel\Large\LargeExcelDatabaseImportEngine;

$result = (new LargeExcelDatabaseImportEngine())->importToSql(
    __DIR__ . '/data/import.xlsx',
    $pdo,
    'customers',
    [
        'sheet' => 'Customers',
        'with_header' => true,
        'chunk_size' => 1000,
        'batch_size' => 500,
        'resume' => true,
    ]
);
```

Install `mnb/mnb-phpexcel-database` alone when XLSX-specific streaming imports are not required.
