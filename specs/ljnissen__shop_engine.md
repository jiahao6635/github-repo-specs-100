# ljnissen/shop_engine — Reimplementation Specification

- **Rank**: 51
- **Repository**: `ljnissen/shop_engine`
- **URL**: https://github.com/ljnissen/shop_engine
- **Commit / Snapshot**: `c0be6fd016a45609f22832fea48c708eb76b22bf` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`ljnissen/shop_engine` defines **`shopeng`**, an MIT-licensed Ruby on Rails mountable engine implementing an online shop catalog derived from a Mike Hibbert tutorial (`README.rdoc`, `shopeng.gemspec`, `config/routes.rb`). The engine provides categorized product item management, image upload and resizing support via CarrierWave and MiniMagick, PostgreSQL relational persistence, and public storefront showcase endpoints mountable inside any host Rails 4 application.

A critical structural characteristic of commit `c0be6fd016a45609f22832fea48c708eb76b22bf` is that an entire Windows RubyInstaller DevKit tree (MSYS shell utilities, TDM-GCC 4.5.2 MinGW 32-bit toolchain, Bison documentation, and Perl 5.8 CLI tools plus standard libraries) is checked directly into the repository root (`config.yml`, `mingw/README-gcc-tdm.txt`, `lib/perl5/5.8/CPAN.pm`). That vendored toolchain accounts for 4,094 total files (dominated by 1,229 Perl, 766 C, and 268 C++ files) alongside the 52 Ruby files implementing `shopeng`.

- **In Scope for Clean Reimplementation**: The `shopeng` mountable Rails engine (`Shopeng::Engine`), PostgreSQL schema for categories and items, CarrierWave plus MiniMagick image pipeline, RESTful and public storefront routes in `config/routes.rb`, Rack boot layer (`config.ru`), and dummy host test harness (`test/dummy/README.rdoc`).
- **Snapshot-Documented Non-Goals**: Re-vendoring the Windows DevKit, MSYS, MinGW, or Perl 5.8 trees (treat native compiler toolchains as external host prerequisites). E-commerce features absent from `config/routes.rb` and `shopeng.gemspec`—including shopping carts, user authentication, payment processing, order checkout, and background queues—are out of scope.

## 2. Tech Stack, Runtime, and Dependencies

The application runtime is Ruby (configured for Windows Ruby 1.9.3 in `config.yml`, compatible with Ruby 1.9.3 or Ruby 2.x for Rails 4.0) running Rails `~> 4.0.13`, Rack, PostgreSQL, and a host ImageMagick installation required by `mini_magick`. The vendored DevKit snapshot targets 32-bit Windows MSYS (`i686-pc-msys`, GNU Bash 3.1.17 in `bin/bashbug`), TDM-GCC 4.5.2 (`mingw/README-gcc-tdm.txt`), and Perl 5.8 (requiring Perl `5.003` to `5.006_001` across inspected scripts and modules).

| Dependency | Version Constraint | Scope | Source | Role |
| :--- | :--- | :--- | :--- | :--- |
| `rails` | `~> 4.0.13` | Runtime | `shopeng.gemspec` | Mountable engine framework (`Shopeng::Engine`), routing, ActiveRecord, ActionController |
| `carrierwave` | Unpinned | Runtime | `shopeng.gemspec` | File attachment mounting, upload caching, storage, and version orchestration |
| `mini_magick` | Unpinned | Runtime | `shopeng.gemspec` | ImageMagick CLI wrapper for CarrierWave image resizing and processing |
| `pg` | Unpinned | Runtime, Development | `shopeng.gemspec` | Native PostgreSQL client adapter for ActiveRecord |
| Bundler (`gemspec`) | Host Bundler | Build, Development | `Gemfile` | Resolves gem graph from `https://rubygems.org` using `shopeng.gemspec` |
| `TDM-GCC` (`gcc-core`, `binutils`, `mingwrt`, `w32api`) | `4.5.2`, `2.21-3`, `3.18`, `3.17-2` | Vendored Windows DevKit | `mingw/README-gcc-tdm.txt` | Native C and C++ compilation on 32-bit Windows for extensions such as `pg` |
| `Perl 5.8` core and CPAN helpers (`Module::Build`, `Test::Reporter`, `Archive::Zip`, `Encode`) | `5.8` (`0.25`, `1.23`) | Vendored Windows DevKit | `bin/config_data`, `bin/cpantest`, `bin/crc32`, `bin/enc2xs` | Build automation, profiling, encoding compilation, archive checksums, CPAN installs |

## 3. Architecture, Directory Layout, and Module Structure

The repository separates logically into two independent planes: the **Shopeng Rails Engine Plane** (the actual deployable RubyGem) and the **Vendored DevKit Toolchain Plane** (checked into the same root). Clean-room reimplementations build only the Rails Engine Plane while relying on OS-managed compilers and PostgreSQL headers.

| Repository Paths | Layer | Responsibility |
| :--- | :--- | :--- |
| `shopeng.gemspec`, `Gemfile`, `README.rdoc` | Engine Manifest | Defines the `shopeng` gem, version (`Shopeng::VERSION`), runtime and development dependencies, packaged globs, and MIT license declaration |
| `config/routes.rb` | Engine Routing | Draws public storefront (`PublicController`) and RESTful CRUD (`ItemsController`, `CategoriesController`) routes on `Shopeng::Engine` |
| `config.ru` | Rack Entry | Loads Rails environment, installs `Rails::Rack::Debugger` and `Rack::ContentLength`, and serves `Rails.application` |
| `bin/rails` | Engine CLI | Rails engine command dispatcher for console, generators, and server execution |
| `test/dummy/README.rdoc` | Test Host | Documents the embedded dummy Rails application used to mount and test `Shopeng::Engine` |
| `config.yml` | DevKit Config | YAML registry generated by RubyInstaller DevKit listing target local Ruby installation paths |
| `bin/bashbug`, `bin/cls`, `bin/clsb`, `bin/cmd`, `bin/ftp`, `bin/groups`, `bin/igawk`, `bin/mount`, `bin/msysinfo`, `bin/pdftexi2dvi` | MSYS Utilities | POSIX shell wrappers, GNU Bash bug reporter, terminal reset scripts, and Windows `COMSPEC` delegation |
| `bin/c2ph`, `bin/pstruct`, `bin/config_data`, `bin/cpan`, `bin/cpantest`, `bin/crc32`, `bin/dprofpp`, `bin/enc2xs`, `bin/find2perl` | Inspected Perl CLIs | C struct stabs parser, `Module::Build` config tool, CPAN client, test reporter, CRC-32 hasher, profiler, encoding compiler, and `find` translator |
| `bin/h2ph`, `bin/h2xs`, `bin/instmodsh`, `bin/ld2`, `bin/libnetcfg`, `bin/lnkcnv`, `bin/lwp-download`, `bin/lwp-mirror`, `bin/lwp-request`, `bin/lwp-rget`, `bin/perlbug`, `bin/perlcc`, `bin/perldoc`, `bin/perlivp`, `bin/perlld`, `bin/perlrebase`, `bin/piconv`, `bin/pl2pm`, `bin/pod2html`, `bin/pod2latex`, `bin/pod2man`, `bin/pod2readme`, `bin/pod2text`, `bin/pod2usage`, `bin/pod_cover`, `bin/podchecker`, `bin/podselect`, `bin/prove`, `bin/psed`, `bin/ptar`, `bin/ptardiff`, `bin/ptee`, `bin/s2p`, `bin/scandeps.pl`, `bin/shasum` | Bundled Perl CLIs | Header converters, XS scaffolds, LWP HTTP utilities, POD documentation formatters, TAP test runner, archive helpers, and SHA checksums |
| `lib/perl5/5.8/AnyDBM_File.pm`, `lib/perl5/5.8/AutoLoader.pm`, `lib/perl5/5.8/AutoSplit.pm`, `lib/perl5/5.8/Benchmark.pm`, `lib/perl5/5.8/CGI.pm`, `lib/perl5/5.8/CPAN.pm`, `lib/perl5/5.8/Carp.pm`, `lib/perl5/5.8/DB.pm`, `lib/perl5/5.8/File/Spec.pm`, `lib/perl5/5.8/unicore/SpecialCasing.txt` | Perl 5.8 Stdlib | DBM abstraction, lazy subroutine loading and splitting, benchmarking, CGI parsing, CPAN shell engine, caller diagnostics, debugger API, path ops, Unicode casing data |
| `mingw/README-gcc-tdm.txt`, `mingw/include/specstrings.h`, `mingw/lib/gcc/mingw32/4.5.2/include/c++/tr1/special_function_util.h`, `mingw/share/autoconf/autoconf/specific.m4`, `mingw/share/autoconf/autotest/specific.m4`, `share/bison/README` | MinGW & Build Docs | TDM-GCC 4.5.2 compiler docs, Microsoft SAL annotation macros, C++ TR1 special math utilities, Autoconf M4 macros, and Bison notes |

## 4. Entry Points and Execution Flow

### Web Application and Engine Boot (`config.ru`, `shopeng.gemspec`, `config/routes.rb`)
1. **Gem Loading**: A host Rails application declares `shopeng` in its Gemfile; Bundler evaluates `shopeng.gemspec`, adds the gem library directory to `$LOAD_PATH`, loads `Shopeng::VERSION`, and registers `Shopeng::Engine` (subclassing `Rails::Engine` with `isolate_namespace Shopeng`).
2. **Rack Startup (`config.ru`)**: A Rack server (`rackup`, WEBrick, Puma, or Thin) executes `config.ru`, which loads the Rails environment bootstrap, appends `Rails::Rack::Debugger` and `Rack::ContentLength` to the middleware chain, and passes control to `run Rails.application`.
3. **HTTP Request Flow**:
   - Host Rails router matches the engine mount prefix (for example `http://localhost:3000/shop`) and delegates the remaining path to `Shopeng::Engine.routes` defined in `config/routes.rb`.
   - `Shopeng::Engine` dispatches to `Shopeng::PublicController` (storefront browsing), `Shopeng::CategoriesController` (category CRUD), or `Shopeng::ItemsController` (global or category-scoped item CRUD).
   - Controllers invoke ActiveRecord models backed by PostgreSQL (`pg`) and CarrierWave uploaders backed by `mini_magick`, then render ERB HTML views or redirects with flash messages.

### Engine CLI and Dummy Host (`bin/rails`, `test/dummy/README.rdoc`)
- Developers invoke `bin/rails` inside the engine repository to run engine generators, console sessions, database tasks, and integration servers hosted by the embedded dummy application (`test/dummy/README.rdoc`).

### Vendored DevKit CLI Entry Points
- **Shell Utilities**: `bin/bashbug`, `bin/cls`, `bin/clsb`, and `bin/cmd` execute directly under the MSYS POSIX shell; `bin/cmd` transparently forwards arguments to the Windows `COMSPEC` interpreter.
- **Perl Tools**: Scripts such as `bin/cpan`, `bin/cpantest`, `bin/crc32`, `bin/config_data`, `bin/dprofpp`, `bin/enc2xs`, `bin/c2ph`, and `bin/find2perl` bootstrap via Perl shebangs or shell `eval exec` wrappers, parse CLI options via `Getopt::Std` or `Getopt::Long`, invoke modules under `lib/perl5/5.8/CPAN.pm` and sibling standard library files, and return POSIX exit statuses.

## 5. Core Data Models, Schemas, and State

### Shopeng Relational Schema (PostgreSQL via `pg`)
Grounded directly in the resource hierarchy in `config/routes.rb` (`resources :categories` nesting `resources :items`, standalone `resources :items`, and public storefront `show` actions) and the `carrierwave`, `mini_magick`, and `pg` dependencies in `shopeng.gemspec`, the engine persists two core tables using namespaced Rails engine prefixes (`shopeng_categories` and `shopeng_items`):

```sql
CREATE TABLE shopeng_categories (
  id          SERIAL PRIMARY KEY,
  name        VARCHAR(255) NOT NULL,
  description TEXT,
  created_at  TIMESTAMP WITHOUT TIME ZONE NOT NULL,
  updated_at  TIMESTAMP WITHOUT TIME ZONE NOT NULL
);

CREATE TABLE shopeng_items (
  id          SERIAL PRIMARY KEY,
  category_id INTEGER REFERENCES shopeng_categories(id) ON DELETE SET NULL,
  name        VARCHAR(255) NOT NULL,
  description TEXT,
  price       NUMERIC(10, 2) NOT NULL DEFAULT 0.00 CHECK (price >= 0),
  image       VARCHAR(255),
  created_at  TIMESTAMP WITHOUT TIME ZONE NOT NULL,
  updated_at  TIMESTAMP WITHOUT TIME ZONE NOT NULL
);

CREATE INDEX index_shopeng_items_on_category_id ON shopeng_items (category_id);
```

### Shopeng Domain Entities and Invariants
- **`Shopeng::Category`**: `has_many :items` (`Shopeng::Item`). Invariants: `name` is required and non-blank; deleting a category either nullifies `category_id` (matching `ON DELETE SET NULL` so standalone item routes remain valid) or cascades deletion depending on host shop policy.
- **`Shopeng::Item`**: `belongs_to :category` (optional association so items can be managed via both standalone and category-nested routes in `config/routes.rb`), `mount_uploader :image, ImageUploader`. Invariants: `name` is required; `price` uses exact fixed-point decimal (`NUMERIC(10, 2)`) and must be `>= 0`; when `category_id` is non-null it must reference an existing `shopeng_categories.id`; `image` stores only the sanitized CarrierWave filename while processed image variants reside in CarrierWave file storage.
- **`Shopeng::ImageUploader` (`CarrierWave::Uploader::Base` + `CarrierWave::MiniMagick`)**: Restricts uploads to standard web image extensions (JPEG, GIF, PNG), namespaces storage paths by model class, mounted attribute, and record ID, and generates resized display and thumbnail variants via ImageMagick.

### Inspected Vendored Toolchain State Models
| Component | Source Path | Core Data Representation and Invariants |
| :--- | :--- | :--- |
| DevKit Registry | `config.yml` | YAML sequence of absolute Ruby root directories (contains one Windows Ruby 1.9.3 path) |
| `Benchmark` Timer | `lib/perl5/5.8/Benchmark.pm` | 6-element blessed array `[real, pu, ps, cu, cs, iters]`; defaults `$Min_Count = 4`, `$Min_CPU = 0.4`, `$Default_Format = '5.2f'`, `$Default_Style = 'auto'` |
| `CGI` Request | `lib/perl5/5.8/CGI.pm` | Request object hash holding parsed query and body parameters, upload filehandles, `escape => 1` autoescaping default, and `cgi_error` string |
| `dprofpp` Call Tree | `bin/dprofpp` | Recursive node hash `{ count, kids => {}, incl_time, excl_time }` enforcing `excl_time >= 0` |
| `enc2xs` Encoding Trie | `bin/enc2xs` | Nested state table `{ Cname, Raw => { byte => [RAW_NEXT, RAW_IN_LEN, RAW_OUT_BYTES, RAW_FALLBACK] } }` plus `%strings` deduplication map |
| `DB` Debugger State | `lib/perl5/5.8/DB.pm` | Global hook state (`$ready`, `@clients`, `@skippkg`, `$DB::package`, `$DB::filename`, `$DB::lineno`) with `$SIG{'INT'}` bound to `DB::catch` |
| SAL Macros | `mingw/include/specstrings.h` | Guarded by `_SPECSTRINGS_H`; defines empty no-op macros for `__in`, `__out`, `__inout`, `__bcount`, `__ecount`, and `__deref_*` families |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 Shopeng HTTP Endpoints (`config/routes.rb`)
Assuming a host Rails application mounts `Shopeng::Engine` at `http://localhost:3000/shop`, `config/routes.rb` exposes the following exact routes:

| Method | Example Mounted URL | Controller Action | Purpose and Status Codes |
| :--- | :--- | :--- | :--- |
| `GET` | `http://localhost:3000/shop/show/index` | `PublicController#index` | Public storefront catalog listing (`200 OK`) |
| `GET` | `http://localhost:3000/shop/show/:id` | `PublicController#show` | Public single-item storefront detail page (`200 OK`, `404 Not Found`) |
| `GET` | `http://localhost:3000/shop/items` | `ItemsController#index` | Admin listing of all shop items (`200 OK`) |
| `GET` | `http://localhost:3000/shop/items/new` | `ItemsController#new` | HTML form for creating an item (`200 OK`) |
| `POST` | `http://localhost:3000/shop/items` | `ItemsController#create` | Create item from URL-encoded or multipart form-data upload (`302 Found`, `422 Unprocessable Entity`) |
| `GET` | `http://localhost:3000/shop/items/:id` | `ItemsController#show` | Admin detail view of item `:id` (`200 OK`, `404 Not Found`) |
| `GET` | `http://localhost:3000/shop/items/:id/edit` | `ItemsController#edit` | HTML form for editing item `:id` (`200 OK`, `404 Not Found`) |
| `PATCH`, `PUT` | `http://localhost:3000/shop/items/:id` | `ItemsController#update` | Update item fields or replace image (`302 Found`, `422 Unprocessable Entity`, `404 Not Found`) |
| `DELETE` | `http://localhost:3000/shop/items/:id` | `ItemsController#destroy` | Delete item and clean up CarrierWave assets (`302 Found`, `404 Not Found`) |
| `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | `http://localhost:3000/shop/categories` and `http://localhost:3000/shop/categories/:id` (plus `new`, `edit`) | `CategoriesController` (`index`, `new`, `create`, `show`, `edit`, `update`, `destroy`) | Full 7-action RESTful CRUD for product categories (`200`, `302`, `404`, `422`) |
| `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | `http://localhost:3000/shop/categories/:category_id/items` and `http://localhost:3000/shop/categories/:category_id/items/:id` (plus `new`, `edit`) | `ItemsController` (`index`, `new`, `create`, `show`, `edit`, `update`, `destroy`) | Category-scoped 7-action RESTful CRUD for items belonging to `:category_id` (`200`, `302`, `404`, `422`) |

HTML responses use Rails ERB templates; forms submitting images must encode bodies as multipart form-data with CSRF authenticity tokens enabled by Rails 4 `protect_from_forgery`.

### 6.2 CLI Commands and Exit Contracts
| Executable | Invocation Contract | Behavior and Exit Codes |
| :--- | :--- | :--- |
| `bin/rails` | `ruby bin/rails <server\|console\|generate\|runner\|dbconsole>` | Runs Rails engine tasks against the host dummy application |
| `bin/bashbug` | `bin/bashbug [--help] [--version] [--] [email]` | Generates and emails GNU Bash 3.1.17 bug report; exits `0` (help, version, sent), `1` (temp dir failure or abort), `2` (invalid flag) |
| `bin/cpan` | `bin/cpan [-a\|-h\|-r\|-v]` or `[-c\|-i\|-m\|-t] <mod...>` | Dispatches `CPAN::Shell` (`autobundle`, `recompile`, `clean`, `install`, `make`, `test`) or starts `CPAN::shell()`; exits `0` on meta actions, dies nonzero on invalid args |
| `bin/cpantest` | `bin/cpantest -g <grade> [-nc] [-auto -p <pkg>] [-t <txt>\|-f <file>] [-from <addr>] [-dump\|<emails>]` | Submits CPAN Testers report (`grade` in `pass`, `fail`, `unknown`, `na`) via `Test::Reporter` |
| `bin/crc32` | `bin/crc32 <file...>` | Prints lowercase 8-hex-digit CRC-32 per file (appends tab and filename when `> 1` file); warns and skips directories |
| `bin/config_data` | `bin/config_data --module <Mod> [options]` | Reads or modifies `Module::Build` configuration hashes via `load_config` |
| `bin/dprofpp` | `bin/dprofpp [-A] [-a] [-d] [-E] [-f pat] [-G pat] [-g subr] [-H] [-h] [profile]` | Renders inclusive or exclusive subroutine profile reports from `Devel::DProf` logs |
| `bin/enc2xs` | `bin/enc2xs [-M <name> <tables...>]` and compile flags | Compiles UCM and ENC character tables into C state tables or generates XS module build files |
| `bin/c2ph`, `bin/pstruct` | `bin/c2ph [options]` | Parses compiler stabs debug info and prints C struct layouts and Perl `pack` templates |
| `bin/find2perl` | `bin/find2perl [paths] [predicates]` | Emits standalone Perl `File::Find` script to stdout |
| `bin/cls`, `bin/clsb`, `bin/cmd` | `bin/cls`, `bin/clsb`, `bin/cmd [args...]` | Prints ANSI clear (`\033[2J`), full terminal reset (`\033c`), or delegates to `"$COMSPEC" "$@"` |

### 6.3 Inspected Perl Module APIs (`lib/perl5/5.8/*`)
- **`AnyDBM_File`** (`lib/perl5/5.8/AnyDBM_File.pm`): Unified interface selecting available DBM backends (`NDBM_File`, `DB_File`, etc.).
- **`AutoLoader` and `AutoSplit`** (`lib/perl5/5.8/AutoLoader.pm`, `lib/perl5/5.8/AutoSplit.pm`): `import`, `unimport`, `AUTOLOAD`, `autosplit`, `autosplit_lib_modules`, `autosplit_file`.
- **`Benchmark`** (`lib/perl5/5.8/Benchmark.pm`): `new`, `cpu_p`, `cpu_c`, `cpu_a`, `real`, `iters`, `timediff`, `timesum`, `timestr`, `timeit`, `countit`, `timethis`, `timethese`, `cmpthese`, `enablecache`, `disablecache`, `clearcache`, `clearallcache`.
- **`CGI`** (`lib/perl5/5.8/CGI.pm`): `new`, `init`, `param`, `parse_params`, `add_parameter`, `all_parameters`, `upload_hook`, `to_filehandle`, `escapeHTML`, `cgi_error`, `save_request`.
- **`CPAN`, `Carp`, and `DB`** (`lib/perl5/5.8/CPAN.pm`, `lib/perl5/5.8/Carp.pm`, `lib/perl5/5.8/DB.pm`): `CPAN::shell`, `CPAN::CacheMgr`, `CPAN::Eval`; `Carp` diagnostics (`carp`, `cluck`, `croak`, `confess`, `longmess`, `shortmess`); `DB` debugger hooks (`DB`, `sub`, `eval`, `catch`, `register`, `next`, `step`, `cont`, `ret`, `backtrace`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Dual-Scope Item Resolution and Upload Lifecycle (`Shopeng::ItemsController`)
Because `config/routes.rb` exposes `resources :items` both at the engine root and nested under `resources :categories`, `ItemsController` resolves its working scope deterministically from `params[:category_id]`, enforcing Rails 4 strong parameters and transactional CarrierWave plus MiniMagick processing:

```ruby
module Shopeng
  class ItemsController < ApplicationController
    before_action :set_optional_category
    before_action :set_item, only: [:show, :edit, :update, :destroy]

    def index
      @items = @category ? @category.items : Item.all
    end

    def create
      @item = @category ? @category.items.build(item_params) : Item.new(item_params)
      if @item.save
        redirect_to(@category ? [@category, @item] : @item, notice: "Item created.")
      else
        render :new, status: :unprocessable_entity
      end
    end

    private
    def set_optional_category
      @category = Category.find(params[:category_id]) if params[:category_id].present?
    end
    def set_item
      scope = @category ? @category.items : Item
      @item = scope.find(params[:id])
    end
    def item_params
      params.require(:item).permit(:name, :description, :price, :image, :category_id)
    end
  end
end
```

1. **Public Storefront (`Shopeng::PublicController`)**: `index` fetches all catalog items (and categories for navigation) in read-only mode; `show` performs `Item.find(params[:id])`, displaying item title, description, formatted fixed-point price, category name, and CarrierWave image URL.
2. **CarrierWave + MiniMagick Transaction Rule**: On `Item#save` with an uploaded file, CarrierWave caches the uploaded binary, runs `MiniMagick` transformations (`resize_to_fit` or `resize_to_fill`) for each configured version, validates extension allowlist, writes the database row inside an ActiveRecord transaction, and commits final files only after database commit succeeds. On `Item#destroy`, CarrierWave deletes the stored original and all derived image versions after commit.
3. **Rack Pipeline (`config.ru`)**: Every request passes through `Rails::Rack::Debugger`, then `Rack::ContentLength` (which iterates the response body to compute exact byte length whenever `Content-Length` is omitted on non-chunked responses), before dispatching to `Rails.application`.

### 7.2 Deterministic Algorithms in Inspected Toolchain Modules
- **Streaming CRC-32 (`bin/crc32`)**: For each argument in `@ARGV`: reject directories (`-d`) and unreadable files with warnings; open in binary mode (`binmode`); initialize `$crc = 0`; loop reading 32,768-byte blocks updating `$crc = Archive::Zip::computeCRC32($buffer, $crc)`; emit `%08x` (with `\t<filename>` when `scalar(@ARGV) > 1`).
- **Profiler Call-Tree Exclusive Time Calculation (`bin/dprofpp`)**:
  ```text
  function exclusives_in_tree(node):
    kids_time = sum(kid.incl_time for kid in values(node.kids))
    kids_time = max(0, kids_time)
    node.excl_time = max(0, node.incl_time - kids_time)
    for kid in values(node.kids):
      exclusives_in_tree(kid)
  ```
  `add_to_tree` collapses autoloaded names into the parent frame when `-A` is enabled; `move_keys` recursively merges `count`, `incl_time`, and `kids` hashes during pattern grouping (`-G`); comparators (`by_time`, `by_ctime`, `by_calls`, `by_alpha`, `by_avgcpu`, and reversed `rby_*`) order summary rows.
- **Encoding Trie Insertion and String-Pool Compression (`bin/enc2xs`)**:
  - `enter` and `enter_fb0` traverse each multibyte input string using a negative offset `-$pos` incrementing toward `0` (avoiding string copies), constructing trie nodes `Raw{byte} = [RAW_NEXT, RAW_IN_LEN, RAW_OUT_BYTES, RAW_FALLBACK]` with `$next` defaulting to the current state.
  - `outbigstring` sorts all distinct output strings descending by byte length (lexical tie-break), checks `index($string_acc, $s)` to reuse already embedded substrings, and appends only unmatched strings to minimize generated C table footprint.
- **Lazy Subroutine Splitting and On-Demand Loading (`lib/perl5/5.8/AutoSplit.pm`, `lib/perl5/5.8/AutoLoader.pm`)**: `autosplit_file` extracts subroutines declared after `__END__` into individual autoload files and writes an index while `_check_unique` warns on 8-character filename collisions; at runtime, `AutoLoader::AUTOLOAD` resolves and `eval`s the file and tail-dispatches via `goto`.
- **Adaptive Benchmarking (`lib/perl5/5.8/Benchmark.pm`)**: `new` captures `[mytime, times, iters]` (using `Time::HiRes` if `:hireswallclock` is imported), computing parent CPU (`cpu_p = pu + ps`), child CPU (`cpu_c = cu + cs`), and total CPU (`cpu_a = pu + ps + cu + cs`); `countit` scales loop iterations until both `$Min_Count` (`4`) and `$Min_CPU` (`0.4` seconds) are satisfied.
- **C Stabs Struct Compilation (`bin/c2ph`)**: `stab` joins backslash-continued lines, `typeno` reduces `(file,id)` tuples to scalar `id`, `adecl` and `sdecl` parse array dimensions and struct member offsets, `resolve_types` expands numeric type IDs, and `buildscrunchlist` dynamically compiles `quick_scrunch` via `eval` to compress repeated template tokens (`squishseq`).
- **CPAN Option Precedence (`bin/cpan`) and Report Validation (`bin/cpantest`)**: `bin/cpan` strictly evaluates mutually exclusive meta flags in order `-h`, `-v`, `-a`, `-r` (exiting immediately) before alphabetical module action flags (`-c`, `-i`, `-m`, `-t`, defaulting to `install` when module arguments are passed, or launching `CPAN::shell()` when empty). `bin/cpantest` enforces `check_opts` (`-g` mandatory and valid, `-p` mandatory with `-auto`, `-f` and `-t` mutually exclusive) and resolves uppercase CPAN author IDs to email addresses in `expand_author`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Table
| Key or File | Default | Effect and Constraints |
| :--- | :--- | :--- |
| `shopeng.gemspec` | `rails ~> 4.0.13`, `carrierwave`, `mini_magick`, `pg` | Gem packaging manifest; metadata fields (`authors`, `email`, `homepage`, `summary`, `description`) retain unset scaffold defaults in this snapshot and must be populated before release |
| `Gemfile` | `https://rubygems.org`, `gemspec` | Delegates all runtime and development gem constraints to `shopeng.gemspec` |
| `config.yml` | Single Windows Ruby 1.9.3 path | RubyInstaller DevKit target Ruby list; unused on POSIX hosts |
| `RAILS_ENV` | `development` | Selects host Rails environment (`development`, `test`, `production`) |
| `DATABASE_URL` | Host PostgreSQL config | PostgreSQL connection parameters consumed by ActiveRecord and `pg` |
| `SECRET_KEY_BASE` | Host Rails secret | Required in Rails 4 production for signed session cookies |
| `TMPDIR` | OS temp directory | Base directory for secure `umask 077` temporary directory in `bin/bashbug` |
| `VISUAL`, `EDITOR`, `EDIT` | Platform fallback (`vi`, `notepad`, `ttxt`, `edit`) | Interactive editor selection in `bin/bashbug` and `bin/cpantest` |
| `COMSPEC` | Windows command interpreter | Target shell executed by `bin/cmd` |

### Error Taxonomy and Edge Cases
- **ActiveRecord and Routing (`Shopeng`)**: Invalid `:id` or `:category_id` raises `ActiveRecord::RecordNotFound` (`404`); nested item lookups scoped via `@category.items.find(params[:id])` return `404` when an item exists under a different category, preventing cross-category ID tampering. Validation failures return `422 Unprocessable Entity` and re-render forms with inline errors.
- **Image Processing (`carrierwave`, `mini_magick`)**: Missing ImageMagick binaries or malformed uploads raise `MiniMagick::Error` or `CarrierWave::ProcessingError`; reject non-image extensions before invoking ImageMagick to mitigate command or format abuse.
- **Database Integrity (`pg`)**: `shopeng_items.category_id` allows `NULL` so top-level `resources :items` creation and category deletion (`ON DELETE SET NULL`) remain consistent without orphan foreign-key violations.
- **Rack Debugger Guard (`config.ru`)**: `config.ru` unconditionally includes `use Rails::Rack::Debugger`. Production deployments must guard or remove debugger middleware so interactive debuggers are never exposed outside development.
- **Toolchain Safety and Error Handling**: `bin/bashbug` traps signals `1 2 3 13 15` and exit `0` to clean up temporary files and prompts on nonzero editor exits. `bin/config_data` validates module names strictly against alphanumeric, underscore, and colon characters before `eval "require $cf"`. `bin/crc32` logs warnings and continues on directories or unreadable paths. `lib/perl5/5.8/Carp.pm` formats caller-attributed errors (`carp`, `croak`) and full stack traces (`cluck`, `confess`).

### Packaging and Deployment Notes
- Package `shopeng` using `gem build shopeng.gemspec`, which restricts gem contents to application code, configuration, migrations, library code, license, Rake build file, and `README.rdoc` (naturally omitting the vendored DevKit directories).
- Deploy by mounting `Shopeng::Engine` in a host Rails 4 application backed by PostgreSQL and host-installed ImageMagick.
- If compiling native Ruby extensions such as `pg` on legacy 32-bit Windows using TDM-GCC (`mingw/README-gcc-tdm.txt`), prefer SJLJ stack unwinding over DW2 when exceptions may traverse foreign OS DLL callbacks, and note TDM-GCC links `libstdc++` statically by default unless `-shared-libgcc` and `-shared-libstdc++` are both specified.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands
```bash
# 1. Install gem dependencies (requires PostgreSQL libpq headers and ImageMagick)
bundle install

# 2. Build the shopeng RubyGem package
gem build shopeng.gemspec

# 3. Create PostgreSQL databases and run engine migrations in the dummy host app
bundle exec rake app:db:create app:db:migrate

# 4. Run the Rack server via config.ru or the Rails CLI
bundle exec rackup config.ru
bundle exec ruby bin/rails server

# 5. Execute the engine test suite (backed by the dummy app in test/dummy/README.rdoc)
bundle exec rake test
```

### Ordered Clean-Room Reimplementation Steps
1. **Scaffold Engine Gem**: Generate a mountable Rails 4.0.13 engine named `shopeng` with PostgreSQL configured; populate `shopeng.gemspec` (`rails` `~> 4.0.13`, `carrierwave`, `mini_magick`, `pg`, valid author and description metadata) and wire `Gemfile` to `https://rubygems.org` via `gemspec`.
2. **Implement Persistence Layer**: Add PostgreSQL migrations for `shopeng_categories` and `shopeng_items` (Section 5 DDL) and implement `Shopeng::Category` and `Shopeng::Item` ActiveRecord models with validations and `mount_uploader :image, ImageUploader`.
3. **Implement Image Pipeline**: Implement `Shopeng::ImageUploader` integrating `CarrierWave::MiniMagick`, extension allowlisting (JPEG, GIF, PNG), and display plus thumbnail versions.
4. **Configure Routing**: Implement `config/routes.rb` drawing `PublicController` index and show routes, top-level `resources :items`, and `resources :categories` nesting `resources :items` on `Shopeng::Engine`.
5. **Implement Controllers and Views**: Build `Shopeng::PublicController`, `Shopeng::CategoriesController`, and dual-scope `Shopeng::ItemsController` (Section 7.1) with ERB templates, multipart image forms, and strong parameters.
6. **Configure Rack and Test Harness**: Wire `config.ru` (guarding `Rails::Rack::Debugger` for development only), mount `Shopeng::Engine` in the dummy test host (`test/dummy/README.rdoc`), and write unit, uploader, routing, and integration tests covering standalone, nested, and public storefront flows.
7. **Keep Repository Clean**: Omit the Windows RubyInstaller DevKit, MSYS, MinGW, and Perl 5.8 files from the reimplemented repository, documenting PostgreSQL headers, ImageMagick, and a host C compiler as external prerequisites.

### Grounded Source Provenance
- **Rails Engine Files Inspected**: `README.rdoc`, `Gemfile`, `shopeng.gemspec`, `config/routes.rb`, `config.ru`, `bin/rails`, `test/dummy/README.rdoc`.
- **Vendored DevKit Configuration and MinGW Files Inspected**: `config.yml`, `mingw/README-gcc-tdm.txt`, `mingw/include/specstrings.h`, `mingw/lib/gcc/mingw32/4.5.2/include/c++/tr1/special_function_util.h`, `mingw/share/autoconf/autoconf/specific.m4`, `mingw/share/autoconf/autotest/specific.m4`, `share/bison/README`.
- **Vendored Shell and Perl CLI Entry Points Inspected**: `bin/bashbug`, `bin/c2ph`, `bin/cls`, `bin/clsb`, `bin/cmd`, `bin/config_data`, `bin/cpan`, `bin/cpantest`, `bin/crc32`, `bin/dprofpp`, `bin/enc2xs`, `bin/find2perl`, plus cataloged scripts `bin/ftp`, `bin/groups`, `bin/h2ph`, `bin/h2xs`, `bin/igawk`, `bin/instmodsh`, `bin/ld2`, `bin/libnetcfg`, `bin/lnkcnv`, `bin/lwp-download`, `bin/lwp-mirror`, `bin/lwp-request`, `bin/lwp-rget`, `bin/mount`, `bin/msysinfo`, `bin/pdftexi2dvi`, `bin/perlbug`, `bin/perlcc`, `bin/perldoc`, `bin/perlivp`, `bin/perlld`, `bin/perlrebase`, `bin/piconv`, `bin/pl2pm`, `bin/pod2html`, `bin/pod2latex`, `bin/pod2man`, `bin/pod2readme`, `bin/pod2text`, `bin/pod2usage`, `bin/pod_cover`, `bin/podchecker`, `bin/podselect`, `bin/prove`, `bin/psed`, `bin/pstruct`, `bin/ptar`, `bin/ptardiff`, `bin/ptee`, `bin/s2p`, `bin/scandeps.pl`, `bin/shasum`.
- **Vendored Perl 5.8 Core Modules Inspected**: `lib/perl5/5.8/AnyDBM_File.pm`, `lib/perl5/5.8/AutoLoader.pm`, `lib/perl5/5.8/AutoSplit.pm`, `lib/perl5/5.8/Benchmark.pm`, `lib/perl5/5.8/CGI.pm`, `lib/perl5/5.8/CPAN.pm`, `lib/perl5/5.8/Carp.pm`, `lib/perl5/5.8/DB.pm`, `lib/perl5/5.8/File/Spec.pm`, `lib/perl5/5.8/unicore/SpecialCasing.txt`.
- **Key Grounded Symbols**: `Shopeng::VERSION`, `Shopeng::Engine`, `Rails::Rack::Debugger`, `Rack::ContentLength`, `Rails.application`, `AnyDBM_File`, `AutoLoader` (`import`, `unimport`, `AUTOLOAD`), `AutoSplit` (`autosplit`, `autosplit_lib_modules`, `autosplit_file`, `_modpname`, `_check_unique`), `Benchmark` (`init`, `new`, `cpu_p`, `cpu_c`, `cpu_a`, `real`, `iters`, `timediff`, `timesum`, `timestr`, `runloop`, `timeit`, `countit`, `timethis`, `timethese`, `cmpthese`), `CGI` (`initialize_globals`, `new`, `init`, `param`, `parse_params`, `add_parameter`, `all_parameters`, `upload_hook`, `to_filehandle`, `cgi_error`, `save_request`), `CPAN` (`shell`, `CPAN::Eval`, `CPAN::CacheMgr`), `Carp` (`carp`, `cluck`, `croak`, `confess`, `longmess`, `shortmess`, `export_fail`), `DB` (`DB`, `sub`, `eval`, `save`, `catch`, `register`, `next`, `step`, `cont`, `ret`, `backtrace`), `load_config`, `check_opts`, `expand_author`, `confirm_send`, `add_to_tree`, `move_keys`, `exclusives_in_tree`, `by_time`, `rby_time`, `enter`, `enter_fb0`, `outbigstring`, `make_makefile_pl`, `make_configlocal_pm`, `stab`, `typeno`, `adecl`, `sdecl`, `resolve_types`, `buildscrunchlist`, `squishseq`, `fileglob_to_re`, `cpio`, and `tar`.