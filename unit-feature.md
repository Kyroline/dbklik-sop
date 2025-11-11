# Feature dan Unit Testing

----

## Tujuan

Unit Testing bertujuan untuk memastikan komponen logika kecil bekerja dengan benar secara terisolasi.

- Memastikan fungsi/metode dasar berjalan benar
- Mencegah bug saat refactor code
- Mendokumentasikan intent logic developer
- Memastikan edge case ditangani

Feature testing bertujuan untuk memastikan alur fitur utama aplikasi berjalan sesuai harapan.

- Memvalidasi alur user / business process
- Pastikan route–controller–middleware–database terhubung benar
- Menjamin security flow (auth, permission, session)
- Mengurangi regresi saat ada update fitur

## Perbedaan

| Aspek | Unit | Feature |
| -------- | ------------------------ | --------------------------- |
| Scope | Fungsi kecil / class | Alur aplikasi / endpoint / module |
| Akses DB | Tidak | Iya |
| Dependency | Isolated (mock jika perlu) | Real environment |
| Tujuan | Validasi logic | Validasi proses dan hasil akhir |
| Contoh | hitungDiskon(); hitungOngkir() | checkOut() |

## Peran dan Tanggungjawab Developer

As a developer, you own the code, you know the code.

| Peran | Penjelasan |
| ----- | ---------- |
| Menulis Unit Test | Untuk logic internal & helper function |
| Menulis Feature Test | Untuk alur fitur yang dibuat |
| Menjamin Reusable Code | Testing memastikan design code modular |
| Mencegah Regresi | Pastikan fitur lama tidak rusak akibat perubahan |
| CI/CD Integration | Menjalankan test sebelum merge/deploy |

---

# Coverage Test

Test Coverage adalah metrik yang menunjukkan berapa persen kode yang sudah diuji oleh test. Semakin tinggi coverage, semakin besar bagian kode yang dijamin keamanannya oleh test.

## Tujuan

- Memastikan bagian kode critical diuji
- Mengurangi bug production
- Standar kualitas tim (misal: min 70% coverage)
- Mengidentifikasi potensi dead code / untested code path

> Tinggi Coverage bukan berarti rendah bug / risiko, tapi coverage rendah pasti berisiko tinggi

---

# Guideline

## Setting up coverage tools

- Cek versi PHP (contoh pakai laragon)

![Cek Versi PHP](./images/cek-versi-php.png)

- Buka link [ini](https://xdebug.org/download) untuk download binary xdebug. Download menyesuaikan dengan versi PHP yang ada

![Cek Versi PHP](./images/pilih-xdebug.png)

- Copy dan paste hasil download ke folder `/ext` didalam folder binary php yang aktif (e.g. `C:\laragon\bin\php\php-8.4.3-nts-Win32-vs17-x64`)

- Buka file konfigurasi `php.ini`. Cari dan replace bagian `[xdebug]` dengan konfigurasi dibawah ini, jika tidak ada cukup ditambahkan di line paling akhir. `zend_extension` diisi dengan lokasi binary xdebug yang didownload pada step sebelumnya.

```
[xdebug]
zend_extension="C:\laragon\bin\php\php-8.4.3-nts-Win32-vs17-x64\ext\php_xdebug-3.5.0alpha2-8.4-nts-vs17-x86_64.dll"
xdebug.mode = coverage,debug,develop
xdebug.start_with_request = yes
```

- Cek instalasi xdebug dengan menjalankan command `php -v` pada cli. seharusnya muncul seperti dibawah

```
PHP 8.4.3 (cli) (built: Jan 15 2025 11:02:41) (NTS Visual C++ 2022 x64)
Copyright (c) The PHP Group
Zend Engine v4.4.3, Copyright (c) Zend Technologies
    with Xdebug v3.5.0alpha2, Copyright (c) 2002-2025, by Derick Rethans
^
|
ini harus ada
```

## Opsional tapi sangat disarankan

Sangat disarankan untuk membuat environtment khusus terutama menyiapkan database khusus testing agar mencegah database development ter-reset. Cukup copy `.env.example` ke `.env.testing` dan isi environment variablenya.

## Menulis feature/unit test

Setiap kali sebelum melakukan commit, tambahkan attribute CoverageFlag pada method atau class terkait fitur yang dibuat. Memberi CoverageFlag diatas class berarti menandai bahwa seluruh method didalamnya masuk ke dalam fitur tersebut

```php
#[CoverageFlag(tag: 'customer-service')]
class CustomerService
{
    public function getCustomerAndPaginate(?string $search, int $perPage = 100): LengthAwarePaginator
    {
        $query = Customer::query();

        if (!empty($search)) {
            $query->where(function ($q) use ($search) {
                $q->where('nama_customer', 'like', '%' . $search . '%')
                  ->orWhere('customer_no', 'like', '%' . $search . '%')
                  ->orWhere('nomer', 'like', '%' . $search . '%')
                  ->orWhere('email', 'like', '%' . $search . '%');
            });
        }
        ......
    }
}
```

atau

```php
class CustomerService
{
    #[CoverageFlag(tag: 'customer-service')]
    public function getCustomerAndPaginate(?string $search, int $perPage = 100): LengthAwarePaginator
    {
        $query = Customer::query();

        if (!empty($search)) {
            $query->where(function ($q) use ($search) {
                $q->where('nama_customer', 'like', '%' . $search . '%')
                  ->orWhere('customer_no', 'like', '%' . $search . '%')
                  ->orWhere('nomer', 'like', '%' . $search . '%')
                  ->orWhere('email', 'like', '%' . $search . '%');
            });
        }
        ......
    }
}
```



### Feature Test

- Pembuatan Feature Test

```bash
php artisan make:test ModuleTest
```

- Menulis Feature Test

```php
class CustomerServiceTest extends TestCase
{
    use DatabaseTransactions;

    /** @test */
    public function test_customer_service_can_get_all_customers(): void
    {
        $customerService = new CustomerService();
        $response = $customerService->getCustomerAndPaginate(null, 10);
        $this->assertInstanceOf(LengthAwarePaginator::class, $response);
    }

    /** @test */
    public function test_customer_service_can_search_customers(): void
    {
        $customerA = Customer::factory()->create([
            'nama_customer' => 'PT Suka Cokelat Unik 12345',
        ]);

        $customerB = Customer::factory()->create([
            'nama_customer' => 'CV Suka Kopi Unik 67890',
        ]);

        $customerService = new CustomerService();
        $response = $customerService->getCustomerAndPaginate('Cokelat Unik 12345', 10);

        $this->assertInstanceOf(LengthAwarePaginator::class, $response);
        $this->assertEquals(1, $response->total());
        $this->assertEquals('PT Suka Cokelat Unik 12345', $response->items()[0]->nama_customer);
    }
}
```

- Menjalankan feature test

```bash
php artisan test --coverage-xml=coverage --coverage-html=coverage
```

- Melihat hasil coverage

Hasil coverage dapat dilihat dengan command

```bash
php scripts/full_coverage.php
```

atau jika ingin lebih detail melihat kode mana saja yang belum tercover oleh test yang dibuat, bisa dengan langsung melihat pada index.html pada folder /coverage yang dihasilkan ketika menjalankan feature test

> Semakin tinggi coverage yang dihasilkan maka semakin baik