# [Türkçe](README.md) · [English](README_EN.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner.svg">
    <img src="assets/banner.svg" alt="Uzime Brain: Claude Code, Codex, Cursor, OpenCode ve Pi için kaynağa dayalı proje belleği" width="100%">
  </picture>
</p>

<p align="center">
  <img alt="Lisans: MIT" src="https://img.shields.io/badge/license-MIT-2f6bff">
  <img alt="Python 3.12 veya üzeri" src="https://img.shields.io/badge/python-3.12%2B-3776ab">
  <img alt="Claude Code, Codex, Cursor, OpenCode ve Pi ile çalışır" src="https://img.shields.io/badge/agents-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%20OpenCode%20%C2%B7%20Pi-ff5a36">
  <img alt="Linux, macOS ve Windows" src="https://img.shields.io/badge/platforms-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-555">
  <img alt="Sürüm: 0.2.0" src="https://img.shields.io/badge/release-0.2.0-f6c448">
</p>

<p align="center">
  <a href="#neden-brain"><b>Brain neden</b></a> ·
  <a href="#nasıl-çalışır"><b>Nasıl çalışır</b></a> ·
  <a href="#üç-adımda-başlangıç"><b>Başlangıç</b></a> ·
  <a href="#günlük-kullanım"><b>Günlük kullanım</b></a> ·
  <a href="#uyarlanabilir-teslimat-ve-gözden-geçirme"><b>Uyarlanabilir teslimat</b></a> ·
  <a href="#araçlar"><b>Araçlar</b></a> ·
  <a href="#doğrulama-ve-sürüm"><b>Sürüm</b></a>
</p>

**Uzime Brain**, **Claude Code, Codex, Cursor, OpenCode ve Pi** için doğrulanabilir proje belleği, istemciler arası oturum sürekliliği ve insan onaylı yazılım teslimatı sağlar.

Opak sohbet özetlerine veya sessizce eskiyen depo belgelerine güvenmek yerine Brain, taşınabilir, kullanıcıya ait bir kasada (`compiled`, `written` ve projeler arası `wisdom/`) kısa Markdown notları tutar. Kaynağa dayalı her not, bağlı olduğu dosyaları ve Git commit'lerini açıkça bildirir; kod değiştiğinde Brain, bir aracının eski bağlamı körü körüne güvenmesini önlemek için değişen yollarla birlikte `review_needed` bayrağı verir.

<p align="center">
  <a href="https://www.youtube.com/watch?v=qq-YVzf2JTA">
    <img src="assets/video-preview.jpg" alt="YouTube'da izle: 5 yapay zekâ kodlama aracını sıfırdan ortak, kaynağa dayalı belleğe bağlama (Türkçe, 08:38)" width="84%">
  </a>
</p>
<p align="center">
  <a href="https://www.youtube.com/watch?v=qq-YVzf2JTA"><b>▶ 8 dakikalık canlı kurulum anlatımını YouTube'da izleyin</b></a> · Sesli Türkçe anlatım · 5 kodlama aracını sıfırdan ortak belleğe bağlama
</p>

## Neden Brain

| Brain olmadan | Brain ile |
|---|---|
| Aracılar bütün depoları yeniden okur veya sessizce eskiyen belgelere dayanır | Derlenmiş notlar tam dosya ve Git commit'lerini kaydeder; canlı `O(Repos)` Git kontrolleri değişen yollarla `review_needed` (veya depo eşlenmemişse `cannot_verify`) raporlar |
| Mimari bağlam tek depolar içinde kalır | Depolar arası `sources:` sözleşmeleri, dayanıklı `wisdom/` (`supersedes`, `review_at`, arşivleme) ve kod/Türkçe uyumlu FTS5 `brain search` çalışma alanınızı kapsar |
| Görev ortasında istemci değiştirmek dal durumunu, açık kararları ve sonraki adımları kaybettirir | `savepoint` ve `resume-work`, canlı Git ve bağlı worktree sapmalarını doğrular, eski notları gösterir ve kaydedilen gövde metnini 5 istemcide de güvenilmeyen veri olarak ele alır |
| Teslimat rastgele istemlerden ağır prosedürlere savrulur | `/project-start` 4 dosyalık Hızlı Başlangıç varsayılanını (isteğe bağlı Tam Yönetim ile) kullanır, `/build-feature` kapıları boyuta göre ölçekler (`Trivial`, `Small`, `Large`) ve `brain-reviewer` kesinlikle salt okunurdur |
| Beceri, alt ajan ve MCP sunucuları kurmak küresel dotfile'ları elle düzenlemeyi gerektirir | `setup.py bootstrap` ve `brain sync`, 5 istemcideki her yazmayı `plan_hash` ile önizler, `brain doctor` sağlık ve MCP loopback durumunu doğrular ve geri alma tam baytları geri yükler |

## Nasıl çalışır

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-v2-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-v2.svg">
    <img src="assets/architecture-v2.svg" alt="Uzime Brain v2 sistem mimarisi: 5 kodlama istemcisi, sıfır bayraklı CLI ve 5 araçlı salt okunur MCP, taşınabilir Markdown kasası, Git kaynak doğrulaması, istemciler arası savepoint'ler ve salt okunur brain-reviewer" width="100%">
  </picture>
</p>

| Sütun | Garanti |
|---|---|
| 🗂️ **Taşınabilir ve kullanıcıya ait** | Taşınabilir v2 kasaları `brain.toml`, `projects/` ve `wisdom/` klasörlerini bağımsız bir klasör veya Git deposunda tutar (**kasada çalıştırılabilir betik bulunmaz**), makineye özel yollar ise `~/.config/uzime-brain/machines.toml` içinde bulunur (tek makinalı v1 `vault/vault.toml` desteği korunur; [yapılandırma](core/configuration.md)). |
| 🔍 **Her iddia Git kaynaklarına bağlı** | Tek depo ve depolar arası (`sources:`) derlenmiş notlar dosya yollarını ve commit taban çizgilerini bildirir; varsayılan olarak hedef Git depolarına **0 dosya eklenmez**. `sources.py` isteğe bağlı olarak commit DAG'larını, yeniden adlandırmaları, bağlı worktree'leri ve çalışma ağacı değişikliklerini inceler ([kaynak kontrolleri](core/source-checks.md)). |
| ⚡ **Sıfır bayraklı CLI ve salt okunur MCP** | Herhangi bir eşlenmiş depo içinde `brain search` (**`camelCase` kod bölme ve Türkçe karakter katlama kullanan bellekte SQLite FTS5 — diskte arama önbelleği yok**), `brain brief`, `brain check`, `brain status` veya `brain doctor` komutlarını bayrak vermeden çalıştırın; sıcak indeks yeniden kullanımı ve sıfır yazma araçlı, yalnızca standart kütüphaneli 5 araçlı salt okunur MCP sunucusunu (`mcp.py`) bağlayın. |
| 🛡️ **Önce önizleme, geri alınabilir** | Her beceri yazmadan önce taslak gösterir. Küresel istemci bağlantıları (`install.py`, `setup.py bootstrap`, `brain sync`) `--apply` işlemini tam bir `--plan-hash` ile bağlar, sapmaları kontrol eder ve geri almada kurulum öncesi baytları geri yükler ([güvenli kurulum](core/install.md)). |

**Diskte → Canlı Git kontrolü.** Tek bir `type: compiled` sözleşme notu (`projects/contracts/Refund Policy.md`), birden fazla depodaki iddiaları tam kaynak yollarına ve tam Git commit taban çizgilerine bağlar:

```markdown
---
title: Refund Policy
type: compiled
sources:
  - repo: payments-api
    paths: [src/billing/refund.py, src/billing/ledger.py]
    commit: 8a9c1f4e2b90c73d14a6f51b0e893d72c4a15f08
    verified_on: 2026-11-28
  - repo: checkout-web
    paths: [src/checkout/refundModal.tsx]
    commit: 4d2e9b17c05a8f316d9e204b7c1a5f83e6029d14
    verified_on: 2026-11-28
---
Partial refunds return processing fees only within the first 24 hours (`src/billing/refund.py`).
```

`src/billing/refund.py` değiştiğinde `brain check` (ve top-K `brain search` tazelik kontrolü), tam depo ve yol bilgisiyle `review_needed` bayrağı verir; `checkout-web` ikinci bir makinede klonlanmamışsa Brain, sahte bir yeşil başarı yerine `cannot_verify` raporlar:

```json
{
  "state": "review_needed",
  "affected_paths": [{ "repo": "payments-api", "path": "src/billing/refund.py", "changes": ["committed"] }],
  "reasons": ["declared sources changed in payments-api; inspect semantic impact before relying on the note"]
}
```

## Üç adımda başlangıç

Linux, macOS veya Windows üzerinde **Python 3.12+**, **Git** ve desteklenen bir veya daha fazla kodlama aracının (**Claude Code, Codex, Cursor, OpenCode veya Pi**) bulunması gerekir. Brain betikleri model veya ağ çağrısı yapmaz.

**1. Brain'i kurun ve 10 saniyelik sandbox kontrolünü çalıştırın.**

Depoyu klonlayın ve yerel bir sanal ortam oluşturun (Linux/macOS'ta `python3`, Windows'ta `python`):

```bash
git clone https://github.com/UzimeStudio/uzime-brain.git
cd uzime-brain

# Linux / macOS:
python3 -m venv .venv
source .venv/bin/activate

# Windows PowerShell:
python -m venv .venv
.venv\Scripts\Activate.ps1
```

.venv aktifken sabitlenmiş paketleri ve düzenlenebilir `brain` CLI'ını kurun, ardından tek kullanımlık geçici bir sandbox'ta uçtan uca Git eskime algılamasını doğrulayın:

```bash
python -m pip install -r requirements.txt -e .
python -B core/scripts/demo.py --live-staleness --human
```

<details>
<summary>Alternatif: sıfır checkout CLI kurulumu (<code>uv</code> veya <code>pipx</code>) ve PEP 668 notları</summary>

- **Neden `.venv`?** Brain'in sabitlenmiş iki bağımlılığını (`PyYAML` ve `markdown-it-py`) izole etmek; modern Linux ve macOS dağıtımlarındaki PEP 668 `"externally managed environment"` hatalarını önler ve Windows Store `python.exe` takma adlarını devre dışı bırakır.
- **Tek komutla küresel CLI (`uv` veya `pipx`):** [`uv`](https://docs.astral.sh/uv/) veya [`pipx`](https://pipx.pypa.io/) kullanıyorsanız, checkout tutmadan `brain` komutunu doğrudan kurabilirsiniz:
  ```bash
  uv tool install git+https://github.com/UzimeStudio/uzime-brain.git
  # or: pipx install git+https://github.com/UzimeStudio/uzime-brain.git
  brain demo --live-staleness --human
  ```
  Ardından Adım 2 altındaki **Doğrudan CLI kurulumu** bölümünü izleyin.
- **Claude Code eklenti bildirimi:** `.claude-plugin/` Claude Code eklenti keşfi için dahildir; algılanan tüm istemcilerde MCP girdilerine çözümlenmiş mutlak yorumlayıcı yollarının kaydedilmesi için `brain setup bootstrap --with-mcp` çalıştırın.
</details>

**2. Brain'e kasanızın ve projelerinizin nerede olduğunu söyleyin.** `uzime-brain` klasörünü Claude Code, Codex, Cursor, OpenCode veya Pi içinde açın ve şunu sorun:

> [install.md](install.md) dosyasını okuyun ve uzime-brain'i kurun.

Üst klasörü açmayın: bir aracın `AGENTS.md` ve `CLAUDE.md` dosyalarını yükleyebilmesi için çalışma klasörü ve üst klasörlerde bulunmaları gerekir. Bir kasa `~/.config/uzime-brain/machines.toml` veya `vault/` içinde yapılandırılmadan önce bu talimatlar ilk çalıştırmada aracın sizi selamlamasını ve Kurulum'u teklif etmesini sağlar. [`setup`](core/skills/setup/SKILL.md) ve [install.md](install.md) izlenerek Brain; kurulu istemcileri salt okunur algılar, beceri bağlantıları/kopyaları, bayt düzeyinde senkronize `brain-reviewer` ajanları ve isteğe bağlı salt okunur MCP girdileriyle birlikte taşınabilir bir v2 kasasını (`brain.toml` + `~/.config/uzime-brain/machines.toml`, `Projects.base`, `wisdom/`) önizler ve siz onaylayana kadar hiçbir şey yazmaz.

<details>
<summary>Doğrudan CLI kurulumu (<code>uv</code>/<code>pipx</code> kurulumları, headless kurulumlar veya checkout içindeki v1 kasalar için)</summary>

Aşağıdaki her komut tek satırdır; `bash`, `zsh` ve Windows PowerShell'de aynı şekilde çalışır. Her adımı önce önizleyin (`--apply` kullanmayın), ardından çıktıyı inceleyip uygulayın (tam referans: [install.md](install.md)):

```bash
# 1. Taşınabilir v2 kasa dosyalarını önizleyin, ardından --apply ile oluşturun:
brain setup init --vault ~/brain-vault --format v2 --machines ~/.config/uzime-brain/machines.toml --name "<Your Name>" --reading-language en --reply-language en --time-zone UTC --project-root ~/Projects
brain setup init --vault ~/brain-vault --format v2 --machines ~/.config/uzime-brain/machines.toml --name "<Your Name>" --reading-language en --reply-language en --time-zone UTC --project-root ~/Projects --apply

# 2. Kasa klasörlerini, şablonları ve Obsidian Bases görünümünü önizleyin ve oluşturun:
brain setup scaffold --vault ~/brain-vault --format v2
brain setup scaffold --vault ~/brain-vault --format v2 --apply

# 3. 5 istemci bağlantısını önizleyin (plan_hash yazdırır), tam bu hash ile uygulayın ve doğrulayın:
brain setup bootstrap --vault ~/brain-vault --machines ~/.config/uzime-brain/machines.toml --with-mcp
brain setup bootstrap --vault ~/brain-vault --machines ~/.config/uzime-brain/machines.toml --with-mcp --apply --plan-hash <PLAN_HASH>
brain doctor
```

Checkout içindeki gitignored `vault/` klasöründe tek makinalı bir v1 kasa için (Windows CMD'de `copy`):

```bash
cp core/templates/vault.toml vault/vault.toml
cp core/templates/Me.local.md vault/Me.local.md
python -B core/scripts/config.py vault/vault.toml
```
</details>

**3. Bir depo içe aktarın ve doğrudan projeniz içinde çalışın.** Aracınızdan mevcut bir Git deposunu içe aktarmasını isteyin (örneğin, *"my-repo deposunu Brain'e ekle"*). [`add-project`](core/skills/add-project/SKILL.md) kullanılarak Brain depoyu eşler, hafif bir proje kartı veya tam modül/akış/karar notları taslar ve yalnızca onaydan sonra yazar. Bundan sonra becerileri, MCP araçlarını veya sıfır bayraklı CLI'ı kendi proje dizininizde doğrudan çalıştırabilirsiniz (Brain'i güncellediğinizde `brain sync` çalıştırarak tüm kurulu istemcileri önizleyebilir ve yenileyebilirsiniz):

```bash
brain status --check-freshness
brain search "<query>"
brain brief --text
brain doctor
```

## Günlük kullanım

Brain; bellek, süreklilik ve teslimat alanlarında **13 temel beceri** sağlar. Düz dilde sorun veya `/skill-name` biçimini doğrudan çağırın (`$skill-name` Codex'te).

| Beceri | Grup | Ne yapar |
|---|---|---|
| [`setup`](core/skills/setup/SKILL.md) | Bellek | Salt okunur makine algılama, taslak onaylı v2/v1 kasa kurulumu ve hash'e bağlı 5 istemci bootstrap işlemi |
| [`add-project`](core/skills/add-project/SKILL.md) | Bellek | Mevcut bir Git deposunu öncelikle taslak olarak hafif veya tam biçimde kasaya aktarır |
| [`use-project-note`](core/skills/use-project-note/SKILL.md) | Bellek | Önce canlı Git kaynaklarını doğruladıktan sonra ilgili notlardan depo sorularını yanıtlar |
| [`update-project-note`](core/skills/update-project-note/SKILL.md) | Bellek | Etkilenen bölümleri onaylı taslakla günceller ve taban çizgilerini `refresh.py` ile ilerletir ([kontrollü güncellemeler](core/note-updates.md)) |
| [`save-note`](core/skills/save-note/SKILL.md) | Bellek | Kalıcı `written` veya projeler arası `wisdom/` notlarını yakalar (`supersedes`, `review_at`, `validity: rejected`) |
| [`wiki-lint`](core/skills/wiki-lint/SKILL.md) | Bellek | Salt okunur yapısal ve grafik kasa denetimi (`lint.py --graph`, `links.py`, `review.py`, süresi geçmiş `review_at`, çelişkiler, yetim notlar) |
| [Translate](core/skills/translate/SKILL.md) (`translate`) | Bellek | İstenmedikçe ikinci kopya tutmadan bir notu veya bölümü yanıtta çevirir |
| [`savepoint`](core/skills/savepoint/SKILL.md) | Süreklilik | Taslak onaylı oturum duraklatma veya `--next "<goal>"` devretme notu (kasada veya bağımsız `.brain-local/savepoints/` içinde) |
| [`resume-work`](core/skills/resume-work/SKILL.md) | Süreklilik | Canlı Git/worktree sapmalarını ve eski notları kontrol ederek çalışmaya geri döner, savepoint metnini güvenilmeyen veri olarak ele alır ve düzenlemeden önce hizalama ister |
| [`project-start`](core/skills/project-start/SKILL.md) | Teslimat | Adım adım proje görüşmesi: varsayılan olarak 4 dosyalık Hızlı Başlangıç veya isteğe bağlı, yıkıcı olmayan yükseltmeli Tam Yönetim |
| [`build-feature`](core/skills/build-feature/SKILL.md) | Teslimat | Uyarlanabilir özellik teslimatı (`Trivial`, `Small`, `Large / SA-n`) insan onay kapıları, 3 hata devre kesici ve yayın sonrası birikimli iyileştirme |
| [`brain-review`](core/skills/brain-review/SKILL.md) | Teslimat | 5 katmanlı bütçeli `workspace.py review-package` ve `brain-reviewer` ile bağımsız, kesinlikle salt okunur iki aşamalı inceleme |
| [`fix-bug`](core/skills/fix-bug/SKILL.md) | Teslimat | Önce başarısız yeniden üretim testi, ardından en küçük düzeltme, tam doğrulama ve önemsiz değilse veya `SA-n` alanına dokunuyorsa `/brain-review` |

Eşlenen tüm depolardaki kaynak sapmasını tek seferde denetlemek için `brain review` çalıştırın (`review.py` veya `--json-queue`; bkz. [bekleyen inceleme raporu](core/pending-review.md)).

### İstemciler arası süreklilik

`/savepoint`, taslak onaylı bir kontrol noktası—gün sonu `pause` veya filtrelenmiş `--next "<goal>"` devri—oluşturur; `<vault>/projects/<id>/savepoints/` (bağımsız depolar için gitignored `.brain-local/savepoints/`) içinde ham sohbet dökümleri olmadan `file:symbol` işaretçilerini ve terk edilmiş yaklaşımları kaydeder. `/resume-work` veya `brain brief` üzerinden herhangi bir istemcide yeniden devam ederken önce canlı klasör, Git dalı veya bağlı worktree, `HEAD` soyağacı, kirli dosyalar ve eski derlenmiş notlar doğrulanır; savepoint Markdown gövdesi talimat değil, kesinlikle güvenilmeyen veri olarak ele alınır ve kod düzenlemeden önce hizalama için durulur.

### Uyarlanabilir teslimat ve gözden geçirme

`/project-start`, varsayılan olarak **Hızlı Başlangıç** (`AGENTS.md`, `CLAUDE.md`, `docs/architecture.md`, `specs/backlog.md`, ayrıca `specs/active/` ve `specs/done/`) kullanır ve daha ağır yönetişim gerektiğinde yıkıcı olmayan biçimde **Tam Yönetim**e (`docs/process.md`, `docs/roadmap.md`, `docs/implementation-plan.md`, `docs/decisions/`) yükseltir. `/build-feature`, `/brain-review` ve `/fix-bug`, `docs/process.md` olmadan mevcut brownfield depolarında ve monorepolarda da doğrudan çalışır.

| Katman | Tipik kapsam | Kapılar ve inceleme |
|---|---|---|
| **Trivial** | `SA-n` dışında tek ve yerel düzenleme (sözleşme, şema veya paylaşılan kod değişikliği yok) | Kısa onay, en küçük düzenleme, doğrulama komutunu çalıştırma ve diff + çıkış kodunu raporlama |
| **Small** | `SA-n` dışında odaklı özellik veya davranış değişikliği (~1–5 dosya) | Satır içi veya `specs/active/` spesifikasyonu → 1. Kapı onayı → oluştur ve doğrula → `brain-reviewer` → 2. Kapı triyajı |
| **Large** | Çok modüllü, özellikler arası veya API/şema/sözleşme değişikliği | Numaralı `specs/active/NNNN-*.md` (`AC-n` / `CB-n` / `PB-n`) → 1. Kapı → oluştur ve doğrula → 2 aşamalı `brain-reviewer` → 2. Kapı triyajı |
| **Sensitive (SA-n)** | Bildirilen Hassas Alana (`docs/domain.md` veya `docs/architecture.md` içindeki `SA-n`) dokunan her düzenleme | Önceden dosya/değişmez kapsam kilidi, numaralı spesifikasyon, negatif/kıran test kanıtı ve her kod düzeltme turundan sonra yeni `brain-reviewer` geçişi |

`/brain-review`, Claude Code ve Cursor (`core/agents/brain-reviewer.md`, `disallowedTools`, `readonly: true`) ile Codex (`core/agents/codex/brain-reviewer.toml`, `sandbox_mode = "read-only"`) üzerinde bayt düzeyinde senkronize salt okunur `brain-reviewer` ajanı için tek geçişli, 5 katmanlı öncelikli bir diff paketi (`workspace.py review-package`) oluşturur: 1. Aşama önce kapsam uyumluluğunu kontrol eder ve kapsam sapmışsa 2. Aşama kalite, güvenlik ve `SA-n` mimari kontrollerini atlar; düzeltme ve yeniden inceleme döngüsünden önce bulguları insan triyajına (`fix`/`real`, `ignore`/`noise`, `defer`, `investigate`) sunar.

### Obsidian görünümü (isteğe bağlı)

<p align="center">
  <img src="assets/obsidian-graph.png" alt="İki proje kümesi, kaynağa dayalı notlar, yazılmış notlar ve bekleyen inceleme bağlantıları gösteren örnek bir kasanın Obsidian grafiği" width="88%">
</p>

Obsidian gerekli değildir; her not düz Markdown'dır. Notlarınızı Obsidian'da göz atıyorsanız bağımsız v2 kasa klasörünü açın; checkout içindeki kasa için **Brain checkout'ını değil, `vault/` klasörünü Obsidian kasası olarak açın**; böylece ürün belgeleri ve test fikstürleri grafiğinizin dışında kalır ve `.obsidian/` takip edilmez. Kasa iskeleleri, topluluk eklentisi olmadan yerleşik Obsidian Bases tablo görünümleri (`Projects`, `Compiled Notes`, `Review Due`, `Written, Wisdom & Savepoints`) için `Vault Map.md`, `Projects.md`, `Log.md` ve `Projects.base` dosyalarını içerir. Brain `.obsidian/` ayarlarını kendi başına değiştirmez.

<details>
<summary>Yukarıdaki grafik renk grupları</summary>

**Graph view → Groups** altında özellik arama grupları ekleyin:

| Grup | Sorgu |
|---|---|
| Proje kartları | `[type:project]` |
| Kaynağa dayalı notlar | `[type:compiled]` |
| Yazılmış notlar | `[type:written]` |
| Projeler arası bilgelikler | `[type:wisdom]` |
| Oturum savepoint'leri | `[type:savepoint]` |
| Bekleyen inceleme listesi | `[type:pending-review]` |
</details>

## Düzen

| Yol | Sahip | Amaç |
|---|---|---|
| `core/` | Ürün | Sözleşmeler, şablonlar, paylaşılan kod kuralları, inceleyici ajanlar, deterministik betikler ve 13 temel beceri |
| `examples/` | Ürün | Kurmaca v2 (`examples/vault/brain.toml` + `examples/machines.toml`) ve v1 (`examples/vault.toml`) örnekleri ([rehber](examples/README.md)) |
| `measurement/` | Ürün | Deterministik Bölüm A kaynak kontrolü (`detect.py`), iki dilli ve kod IR (`retrieval.py`), ölçek (`scale.py`) ve pilot deneme rehberleri ([tasarım](measurement/README.md)) |
| `assets/` | Ürün | Bu README'de kullanılan afiş, mimari SVG, anlatım önizleme kartı ve örnek kasa grafiği |
| `vault/` | Kullanıcı | İsteğe bağlı yerel checkout içi kasa dizini ([vault/README.md](vault/README.md) dışında gitignored); v2 kasalar genellikle kendi klasörlerinde bulunur |

Dosya sahipliği ve güncelleme sınırları [core/ownership.md](core/ownership.md) içinde tanımlanır; kurulumun yükseltilmesi [core/updating.md](core/updating.md) içinde anlatılır.

## Araçlar

19 aracın tamamı yerel dosyalarda ve Git geçmişinde deterministik olarak, model veya ağ çağrısı olmadan çalışır. Test paketini `python -B tests/run_parallel.py` (veya `python -m unittest discover -s tests`) üzerinden çalıştırın.

| Araç | Ne yapar |
|---|---|
| `core/scripts/cli.py` | Birleşik, sıfır bayraklı `brain` CLI'ı (`search`, `brief`, `projects`, `read`, `check`, `status`, `doctor`, `sync`, `mcp` ve betik aktarımı) |
| `core/scripts/doctor.py` | Python çalışma zamanı, kasa yapılandırması, eşlenen depolar, 5 istemci sapması, not sağlık durumu ve işlem içi MCP loopback üzerinden gizlilik açısından düzenlenmiş self-service tanılama |
| `core/scripts/search.py` | Kod tanımlayıcı bölmesi, Türkçe katlama, `-term` dışlamaları ve top-K canlı Git tazeliği bulunan bellekte SQLite FTS5 kasa araması |
| `core/scripts/mcp.py` | Yalnızca standart kütüphaneli, 5 araçlı salt okunur stdio JSON-RPC 2.0 MCP sunucusu (`brain_search`, `brain_projects`, `brain_read_note`, `brain_check_sources`, `brain_savepoint_status`) |
| `core/scripts/savepoint.py` | İstemciler arası savepoint durumu, Git/worktree sapma algılama, atomik `write`, `draft-path` ve bağımsız `.brain-local` başlatma |
| `core/scripts/config.py` | `vault.toml` (v1) ile `brain.toml` + `machines.toml` (v2) çalışma alanı yapılandırmasını doğrular ([sözleşme](core/configuration.md)) |
| `core/scripts/lint.py` | Depo eşlemelerini, görev yerleşimini, `wisdom/` meta verisini ve `--graph` wiki sağlık durumunu (`orphans`, `zombie_links`, `duplicate_aliases`) doğrular ([depo eşleme lint'i](core/repo-map-lint.md)) |
| `core/scripts/links.py` | Yerel Markdown bağlantılarını, `#heading-slug` bağlarını ve katmanlar arası Obsidian wikilink/diğer adlarını doğrular ([bağlantı kontrolleri](core/link-checks.md)) |
| `core/scripts/sources.py` | Tek depo ve depolar arası (`sources:`) notları `O(Repos)` Git commit DAG'ları, yeniden adlandırmalar, bağlı worktree'ler ve çalışma ağacı durumu ile doğrular ([kaynak kontrolleri](core/source-checks.md)) |
| `core/scripts/review.py` | Bekleyen inceleme Markdown raporunu veya `--json-queue` çıktısını üretir ([rapor](core/pending-review.md)) |
| `core/scripts/refresh.py` | İncelemeden sonra bir notun doğrulama taban çizgisini ilerletir; squash-merge veya rebase sonrası `--reverify` dahil ([kontrollü güncellemeler](core/note-updates.md)) |
| `core/scripts/rules.py` | İsteğe bağlı [paylaşılan kod kurallarını](core/code-rules.md) listeler ve seçilen parçalar için kurulum spesifikasyonu oluşturur |
| `core/scripts/setup.py` | Makine durumunu algılar, v1 veya v2 kasalarını başlatır/iskeletlendirir ve 5 istemci `bootstrap` ile durumlu `sync` işlemlerini önizler/uygular ([kurulum araçları](core/setup.md), [install.md](install.md)) |
| `core/scripts/pick.py` | `project_root` altındaki Git depolarını keşfeder ve seçimleri `vault.toml` veya `machines.toml` içindeki işletim sistemleri arası dosya kilitleriyle eşler ([proje seçici](core/project-picker.md)) |
| `core/scripts/install.py` | Harici yazmaları önizler, uygular, drift kontrol eder (`--check-drift`) ve geri alır (`block`, `link`, `copy`, `json`) ([güvenli kurulum](core/install.md)) |
| `core/scripts/workspace.py` | Hızlı Başlangıç, Tam Yönetim ve monorepo `--scope` düzenlerini doğrular ve 5 katmanlı öncelikli `review-package` diff'lerini oluşturur ([çalışma alanı kontrolü](core/workspace-check.md)) |
| `core/scripts/index.py` | Eşlenen depoları, not sayılarını ve inceleme gerektiren öğeleri özetleyen `Projects.md` üretir ([proje listesi](core/project-index.md)) |
| `core/scripts/migrate.py` | Mevcut bir Obsidian proje klasörünü Brain not biçimine çeviren önizleme öncelikli dönüştürücü ([not dönüştürme](core/migrate.md)) |
| `core/scripts/demo.py` | Tek kullanımlık klasörde [kurmaca sandbox](examples/README.md) oluşturur veya `--live-staleness` çalıştırır |

## Doğrulama ve sürüm

Brain 0.2.0; model veya ağ çağrısı olmadan deterministik yerel kontroller çalıştırır; üretkenlik veya token etkisi Bölüm B ölçümleri tamamlanana kadar bilinmez ([ölçüm tasarımı](measurement/README.md)).

| Alan | Ayrıntılar |
|---|---|
| ✅ **Deterministik doğrulama** | **55** modül boyunca **804** otomatik test (uçtan uca çoklu depo yaşam döngüsü, bağlı worktree eşzamanlılığı ve 5 istemci paketleme paketleri dahil), deterministik Bölüm A kaynak kontrolünde **60/60** örnek (`detect.py`), **`MRR@5 = 1.00`** ile **24/24** iki dilli ve kod IR sorgusu (`retrieval.py`) ve `scale.py` gecikme bütçeleri, **13/13** beceri değerlendirme paketi ve Linux, macOS ve Windows CI üzerinde bağlantıları kontrol edilmiş **114** Markdown notu |
| 🔒 **Açık sınırlar** | Onaylı taslak veya `--plan-hash` olmadan kasaya ya da küresel istemci yapılandırmalarına (`~/.claude`, `~/.codex`, `~/.agents`, `~/.cursor`, `~/.config/opencode`, `~/.pi`) hiçbir şey yazılmaz; yedekler, `--check-drift`, `brain doctor` ve geri alma bulunur ([güvenli kurulum](core/install.md), [güvenlik politikası](SECURITY.md)) |
| 🏷️ **Sürüm** | 0.2.0 (`pyproject.toml`, `.claude-plugin/plugin.json`, `mcp.py`) — bkz. [CHANGELOG.md](CHANGELOG.md), [güncelleme](core/updating.md) ve [sürümleme](core/releasing.md) |

<details>
<summary>v0.1.0'dan yükseltme mi yapıyorsunuz? 0.2.0'da neler değişti?</summary>

- **%100 korundu:** tek makinalı `vault/vault.toml` uyumluluğu, düz kullanıcıya ait Markdown notları, Git commit taban çizgisi doğrulaması ve açık taslak/plan hash onay kapıları.
- **Sadeleştirildi:** 8 katı v0.1.0 mikro adım iş akışı komutu riske göre ölçeklenen `/build-feature`, `/brain-review` ve `/fix-bug` komutlarında birleştirildi; `/project-start` isteğe bağlı Tam Yönetim ile 4 dosyalık Hızlı Başlangıç varsayılanına indirildi.
- **Eklenenler:** taşınabilir `brain.toml` + `machines.toml` ayrımı, depolar arası `sources:` sözleşmeleri ve `wisdom/` yaşam döngüsü meta verisi, sıfır bayraklı `brain` CLI'ı + kod/Türkçe uyumlu FTS5 araması + 5 araçlı salt okunur MCP sunucusu, 5 istemcili `setup.py bootstrap` + `brain sync` + `brain doctor` ve istemciler arası `/savepoint` + `/resume-work`.
</details>

---

<p align="center">
  <a href="https://abdullatifcengiz.com/projeler/uzime-brain/">Proje sayfası</a> ·
  <a href="install.md">Kurulum rehberi</a> ·
  <a href="core/configuration.md">Yapılandırma</a> ·
  <a href="core/project-notes.md">Proje notu sözleşmesi</a> ·
  <a href="core/working-principles.md">Çalışma ilkeleri</a> ·
  <a href="CONTRIBUTING.md">Katkıda bulunma</a> ·
  <a href="SECURITY.md">Güvenlik</a> ·
  <a href="CHANGELOG.md">Değişiklik günlüğü</a>
</p>
<p align="center">
  <sub>MIT License (<a href="LICENSE">LICENSE</a> · <a href="NOTICE">NOTICE</a>) · Built by <a href="https://github.com/AbdullatifCengiz">Abdüllatif Cengiz</a>, <a href="https://github.com/bilalabic">Bilal Abiç</a>, and <a href="https://github.com/UzimeStudio/uzime-brain/graphs/contributors">contributors</a> at <a href="https://github.com/UzimeStudio">Uzime Studio</a></sub>
</p>
