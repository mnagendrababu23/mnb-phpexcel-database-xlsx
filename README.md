# MNB PHPExcel Database XLSX

Optional integration package for importing very large XLSX worksheets into PDO databases without loading the full worksheet into memory.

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
