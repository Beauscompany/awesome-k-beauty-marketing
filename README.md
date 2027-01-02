# Awesome K-Beauty Marketing

K-beauty marketing connects Korean beauty products with shoppers through local positioning, retail channels such as Olive Young, editorial coverage, creator collaborations and commerce. This list collects official starting points for that work across 10 markets (KR, US, JP, TW, CN, VN, TH, ID, PH, MY), plus an open glossary and sale calendar. It is maintained by [BEAUS COMPANY (뷰스컴퍼니)](https://beaus.co.kr/), a Korean beauty marketing agency working in the category since 2013.

Public sources checked: **2026-12-01 KST**. Descriptions are in English; linked resources keep their original languages.

## Contents

- [Data in this repository](#data-in-this-repository)
- [Olive Young entry and ADS](#olive-young-entry-and-ads)
- [International beauty media](#international-beauty-media)
- [Creator seeding programs](#creator-seeding-programs)
- [Agency directories](#agency-directories)
- [Japan: Qoo10 and @cosme](#japan-qoo10-and-cosme)
- [Cosmetics regulation by market](#cosmetics-regulation-by-market)
- [K-beauty search demand map](#k-beauty-search-demand-map)
- [Key terms](#key-terms)
- [Articles by BEAUS COMPANY](#articles-by-beaus-company)
- [Contributing](#contributing)
- [License and citation](#license-and-citation)

## How to use this list

Start with the market's regulator, then check the retailer or platform's own requirements. Use media and creator resources to research audiences and distribution.

Entries link to the responsible regulator, retailer, platform, publisher or service operator. Inclusion is a research aid, not a ranking or an endorsement. Programs may require applications, account access or separate commercial agreements.

**Maintainer disclosure:** BEAUS COMPANY is a commercial agency and operates the creator MCN BROUND. Entries marked *maintainer-owned* are our own pages, not independent coverage.

## Data in this repository

| File | What it is |
| --- | --- |
| [`data/glossary.csv`](data/glossary.csv) | 60 K-beauty marketing terms in English, Korean, Japanese and Traditional Chinese (Taiwan), each with a one-line English definition and an official source URL |
| [`data/calendar.csv`](data/calendar.csv) | 2026 sale events in KR, US, JP and TW (Olive Young Sale, Qoo10 Mega Wari, @cosme BEAUTY DAY, Amazon, momo) with official sources; 2027 rows stay `tbd` until dates are announced |
| [`data/calendar.ics`](data/calendar.ics) | The 16 confirmed events as an all-day calendar you can import |
| [`data/beauty-media.csv`](data/beauty-media.csv) | 90 media outlets by market (KR, US, JP, TW): 46 beauty media, 23 outlets that report Korea news and 21 Korea-travel media, with type, publisher, founding year, website, Instagram, an editorial K-beauty coverage level and one example article |
| [`data/keyword-clusters.csv`](data/keyword-clusters.csv) | Google search demand for K-beauty in six markets (US, JP, TW, KR, HK, SG), grouped into 11 clusters as relative tiers, with example queries and who holds page one (no raw volumes) |
| [`data/articles.csv`](data/articles.csv) | Every BEAUS COMPANY article listed below as a table (language, site, title, summary, link), updated automatically when a new article is published |

The same files are mirrored as datasets on [Hugging Face](https://huggingface.co/datasets/Beausai/k-beauty-marketing) and [Kaggle](https://www.kaggle.com/datasets/beauskorea/k-beauty-marketing). This GitHub repository is the source of truth.

Maintainer profiles for language models: [beaus.co.kr/llms.txt](https://beaus.co.kr/llms.txt) (Korean) and [beausglobal.com/llms.txt](https://beausglobal.com/llms.txt) (English). Wikidata: [Q142346501](https://www.wikidata.org/wiki/Q142346501).

All files are UTF-8. Translations in the glossary are editorial equivalents, not official platform names unless the platform uses them.

## Olive Young entry and ADS

Product listing and advertising are separate decisions. Begin with the retailer's own entry process and advertising documentation.

- **Olive Young product-entry and partnership portal** — [KR · retailer-operated] Overview of product-entry inquiries and the consultation process, including temporary account registration for prospective suppliers.
  Source: [CJ Olive Young partner portal](https://oypartner.cj.net/CJOYP/prvsuser/index/index.fo)
- **Olive Young ADS** — [KR · retailer-operated] Official introduction to Olive Young's retail media products and advertising guidance.
  Source: [Olive Young ADS](https://ads.oliveyoung.co.kr/)
- **Olive Young ADS official partner agencies** — [KR · retailer-operated] The agencies the advertising platform lists. BEAUS COMPANY appears under its Korean name, 뷰스컴퍼니. Contracts and fees are agreed separately between brands and agencies.
  Source: [Official partner agencies](https://ads.oliveyoung.co.kr/3f25b090-8441-8006-bceb-c9c0ca0ebbba)

## International beauty media

<!-- media:start -->
Inclusion does not promise coverage. The full table with type, founding year and Instagram is in [`data/beauty-media.csv`](data/beauty-media.csv). *K-beauty coverage* is our editorial reading of each outlet's recent stories (high / medium / low), with one example link.

### Beauty media

Beauty magazines and beauty news sites, by market.

**Korea**

- [Allure Korea](https://www.allurekorea.com/) — K-beauty coverage: high ([example](https://www.allurekorea.com/2026/02/23/k-%EB%B7%B0%ED%8B%B0-%EB%B8%8C%EB%9E%9C%EB%93%9C%EA%B0%80-%EC%9D%B4%EB%A0%87%EA%B2%8C-%EC%A7%84%ED%99%94%ED%96%88%EB%8B%A4%EA%B3%A0)).
- [Cosmopolitan Korea](https://www.cosmopolitan.co.kr/) — K-beauty coverage: high ([example](https://www.cosmopolitan.co.kr/article/1912035)).
- [Cosmorning](https://www.cosmorning.com/) — K-beauty coverage: high ([example](https://www.cosmorning.com/news/article.html?no=54047)).
- [ELLE Korea](https://www.elle.co.kr/) — K-beauty coverage: high ([example](https://www.elle.co.kr/article/1892661)).
- [Glowpick](https://www.glowpick.com/) — K-beauty coverage: high ([example](https://www.specialtimes.co.kr/news/articleView.html?idxno=486921)).
- [Harper's BAZAAR Korea](https://www.harpersbazaar.co.kr/) — K-beauty coverage: high ([example](https://www.harpersbazaar.co.kr/article/1886725)).
- [Hwahae](https://www.hwahae.co.kr/) — K-beauty coverage: high ([example](https://www.venturesquare.net/?p=1083577)).
- [Jangup Shinmun](https://www.jangup.com/) — K-beauty coverage: high ([example](https://www.jangup.com/news/articleView.html?idxno=100605)).
- [Marie Claire Korea](https://www.marieclairekorea.com/) — K-beauty coverage: high ([example](https://www.marieclairekorea.com/beauty/2026/03/the-next-k-beauty-3-k-marketing)).
- [The Beauty Economy](https://www.thebk.co.kr/) — K-beauty coverage: high ([example](https://www.thebk.co.kr/news/articleView.html?idxno=313037)).
- [COS'IN Korea](https://www.cosinkorea.com/) — K-beauty coverage: medium ([example](https://www.cosinkorea.com/news/article.html?no=58809)).
- [Vogue Korea](https://www.vogue.co.kr/) — K-beauty coverage: medium ([example](https://www.vogue.co.kr/2026/08/06/%EA%B8%80%EB%A1%9C%EB%B2%8C-%EB%B3%B4%EA%B7%B8-%EB%B7%B0%ED%8B%B0-%EC%97%90%EB%94%94%ED%84%B0-16%EC%9D%B8%EC%9D%B4-%EB%A7%90%ED%95%98%EB%8A%94-k-%EB%B7%B0%ED%8B%B0)).
- [W Korea](https://www.wkorea.com/) — K-beauty coverage: medium ([example](https://www.wkorea.com/2026/01/11/%EC%9E%90%EC%9C%A0%EB%A1%AD%EA%B3%A0-%ED%9E%99%ED%95%9C-%EC%A0%A0%EC%A7%80%EB%93%A4%EC%9D%98-k%EB%B7%B0%ED%8B%B0-%EB%B8%8C%EB%9E%9C%EB%93%9C-4)).
- BEAUTY+ (Beautiful)

**United States**

- [Allure](https://www.allure.com) — K-beauty coverage: high ([example](https://milled.com/allure/6-k-beauty-best-of-beauty-winners-you-dont-want-to-miss-IAW9Wk9G13xQzGSc)).
- [BeautyMatter](https://beautymatter.com) — K-beauty coverage: high ([example](https://beautymatter.com/articles/k-beauty-group-goodai-global-files-for-ipo)).
- [Bustle](https://www.bustle.com) — K-beauty coverage: high ([example](https://www.bustle.com/beauty/best-korean-skin-care-products-2026)).
- [Glossy](https://www.glossy.co) — K-beauty coverage: high ([example](https://www.glossy.co/beauty/selfridges-k-beauty-medicube-biodance-counters/)).
- [NewBeauty](https://www.newbeauty.com) — K-beauty coverage: high ([example](https://www.newbeauty.com/view/k-beauty-beyond-10-step-routine)).
- [Refinery29](https://www.refinery29.com/en-us) — K-beauty coverage: high ([example](https://www.refinery29.com/en-us/best-korean-beauty-gifts)).
- [Soko Glam · The Klog](https://sokoglam.com/blogs/theklog) — K-beauty coverage: high ([example](https://sokoglam.com/blogs/theklog/korean-skin-treatments-seoul)).
- [WWD / Beauty Inc](https://wwd.com/beauty-industry-news/) — K-beauty coverage: high ([example](https://wwd.com/beauty-industry-news/beauty-features/sephora-olive-young-reveal-brand-lineup-partnership-1239091767/)).
- [Cosmopolitan](https://www.cosmopolitan.com) — K-beauty coverage: medium ([example](https://www.aol.com/articles/flew-6-000-miles-discover-184300862.html)).
- [Marie Claire (US)](https://www.marieclaire.com) — K-beauty coverage: medium ([example](https://www.marieclaire.com/beauty/korean-beauty-next-generation/)).
- [Into The Gloss](https://intothegloss.com) — K-beauty coverage: low.
- [Byrdie](https://www.byrdie.com)

**Japan**

- [@cosme (アットコスメ)](https://www.cosme.net/) — K-beauty coverage: high ([example](https://www.venturesquare.net/en/991820)).
- [LIPS (リップス)](https://lipscosme.com/) — K-beauty coverage: high ([example](https://www.zaikei.co.jp/releases/3255064/)).
- [MAQUIA](https://maquia.hpplus.jp/) — K-beauty coverage: high ([example](https://maquia.hpplus.jp/skincare/news/124111/)).
- [Mimi Beauty (旧 MimiTV)](https://mimitv.co.jp/) — K-beauty coverage: high ([example](https://ecnomikata.com/ecnews/marketing/46852/)).
- [VOCE](https://i-voce.jp/) — K-beauty coverage: high ([example](https://i-voce.jp/feed/4490093/)).
- [WWDJAPAN (WWDBEAUTY)](https://www.wwdjapan.com/) — K-beauty coverage: high ([example](https://www.wwdjapan.com/articles/2557087)).
- [美的(BITEKI)](https://www.biteki.com/) — K-beauty coverage: high ([example](https://www.biteki.com/2157224/)).
- [LDK the Beauty](https://360life.shinyusha.co.jp/) — K-beauty coverage: medium ([example](https://360life.shinyusha.co.jp/articles/-/54158)).
- [otona ROSY Web (旧 &ROSY)](https://otonamuse.jp/otonarosy/) — K-beauty coverage: medium ([example](https://otonamuse.jp/otonarosy/278658/)).
- [美ST](https://be-story.jp/)

**Taiwan**

- [@cosme TAIWAN (舊 UrCosme)](https://www.cosme.net.tw/) — K-beauty coverage: high ([example](https://www.ctee.com.tw/news/20241205701653-431207)).
- [Bella 儂儂](https://www.bella.tw/) — K-beauty coverage: high ([example](https://www.bella.tw/articles/makeup/59046/3ce-founder-kim-sohee-situea-new-beauty-brand)).
- [COSMOPOLITAN Taiwan 柯夢波丹](https://www.cosmopolitan.com/tw/beauty/) — K-beauty coverage: high ([example](https://www.cosmopolitan.com/tw/beauty/skin/g69658051/top1-2025-olive-young-must-buy/)).
- [ELLE Taiwan 她雜誌](https://www.elle.com/tw/beauty/) — K-beauty coverage: high ([example](https://www.elle.com/tw/beauty/news/g65456238/olive-young-2025-top15-new/)).
- [PopDaily 波波黛莉](https://www.popdaily.com.tw/beauty) — K-beauty coverage: high ([example](https://www.popdaily.com.tw/beauty/1652334)).
- [VOGUE Taiwan](https://www.vogue.com.tw/beauty) — K-beauty coverage: high ([example](https://www.vogue.com.tw/article/%E9%9F%93%E5%9C%8B%E5%BD%A9%E5%A6%9D%E5%93%81%E7%89%8C)).
- [Harper's BAZAAR Taiwan 哈潑時尚](https://www.harpersbazaar.com/tw/beauty/) — K-beauty coverage: medium ([example](https://www.harpersbazaar.com/tw/beauty/skincare/g64427424/2026-olive-young-masks/)).
- [Marie Claire 美麗佳人](https://www.marieclaire.com.tw/beauty) — K-beauty coverage: medium ([example](https://www.marieclaire.com.tw/beauty/news/95853)).
- [女人我最大 (TVBS)](https://woman.tvbs.com.tw/) — K-beauty coverage: medium ([example](https://woman.tvbs.com.tw/beauty/67286)).
- [GirlStyle 台灣女生日常](https://www.girlstyle.com/tw) — K-beauty coverage: low ([example](https://girlstyle.com/tw/article/538349/2026-%E9%9F%93%E5%9C%8B-%E6%88%90%E5%88%86%E4%BF%9D%E9%A4%8A)).

### Korea news for overseas readers

Outlets in each market that regularly report Korean beauty and culture news.

**United States**

- [KED Global (The Korea Economic Daily Global Edition)](https://www.kedglobal.com) — K-beauty coverage: high ([example](https://www.kedglobal.com/beauty-cosmetics/newsView/ked202611030011)).
- [Korea JoongAng Daily](https://koreajoongangdaily.joins.com) — K-beauty coverage: high ([example](https://www.koreajoongangdaily.com/business/olive-young-products-to-be-sold-at-580-us-sephora-stores/12809027)).
- [The Korea Herald](https://www.koreaherald.com) — K-beauty coverage: high ([example](https://www.koreaherald.com/article/10928690)).
- [The Korea Times](https://www.koreatimes.co.kr) — K-beauty coverage: high ([example](https://www.koreatimes.co.kr/southkorea/20260808/k-beauty-has-moved-beyond-the-skincare-aisle)).
- [allkpop](https://www.allkpop.com) — K-beauty coverage: medium ([example](https://www.allkpop.com/article/2025/08/k-beauty-bets-on-male-idols-for-global-growth)).
- [Character Media](https://charactermedia.com) — K-beauty coverage: medium ([example](https://charactermedia.com/olive-young-soon-to-open-first-u-s-stores-in-los-angeles/)).
- [NextShark](https://nextshark.com) — K-beauty coverage: medium ([example](https://nextshark.com/stories/k-beauty-won-the-amazon-cart-the-real-prize-is-your-second-bottle)).
- [Soompi](https://www.soompi.com) — K-beauty coverage: low ([example](https://www.soompi.com/article/1884787wpp/7-makeup-tutorials-straight-from-your-fave-k-pop-idols-to-get-that-gorgeous-glow)).

**Japan**

- [bibinews（ビビニュース）](https://bibinews.jp/) — K-beauty coverage: high ([example](https://bibinews.jp/tirtir-red-cushion-foundation/)).
- [KOREA WAVE](https://koreawave.jp/) — K-beauty coverage: high ([example](https://koreawave.jp/%e9%9f%93%e5%9b%bd%e3%82%aa%e3%83%aa%e3%83%bc%e3%83%96%e3%83%a4%e3%83%b3%e3%82%b0%e3%80%81%e5%88%9d%e3%81%ae%e3%83%a1%e3%82%a4%e3%82%af%e7%89%b9%e5%8c%96%e5%ba%97%e3%82%92%e5%bc%98%e5%a4%a7%e3%81%ab/)).
- [Korepo（コレポ）](https://korepo.com/) — K-beauty coverage: medium ([example](https://korepo.com/archives/1710871)).
- [Kstyle](https://kstyle.com/) — K-beauty coverage: medium ([example](https://kstyle.com/article.ksn?articleNo=2275710)).
- [wowKorea（ワウコリア）](https://www.wowkorea.jp/) — K-beauty coverage: medium ([example](https://www.wowkorea.jp/news/read/506838.html)).
- [聯合ニュース 日本語版](https://jp.yna.co.kr/) — K-beauty coverage: medium ([example](https://jp.yna.co.kr/view/AJP20260702003100882)).
- [DANMEE（ダンミ）](https://danmee.jp/) — K-beauty coverage: low ([example](https://danmee.jp/knews/k-beauty/snowman-photo/)).

**Taiwan**

- [ETtoday星光雲 · 日韓](https://star.ettoday.net/star-category/%E6%97%A5%E9%9F%93) — K-beauty coverage: high ([example](https://fashion.ettoday.net/news/3266410)).
- [Kdaily 韓粉日常](https://thekdaily.com/) — K-beauty coverage: medium ([example](https://thekdaily.com/article/273046)).
- [KSD 韓星網 (KoreaStarDaily)](https://www.koreastardaily.com/tc) — K-beauty coverage: medium ([example](https://www.koreastardaily.com/tc/news/159435)).
- [TVBS新聞網 · 日韓爆米花](https://news.tvbs.com.tw/entertainment/jk-pop) — K-beauty coverage: medium ([example](https://news.tvbs.com.tw/world/4014585)).
- [三立娛樂星聞 · 日韓 (日韓星球)](https://star.setn.com/category/45) — K-beauty coverage: medium ([example](https://www.setn.com/news/1813403)).
- [韓聯社 中文 (韓國聯合通訊社)](https://cb.yna.co.kr/) — K-beauty coverage: medium ([example](https://cn.yna.co.kr/view/ACK20261124000400881)).
- [Kpopn 韓娛最前線](https://www.kpopn.com/) — K-beauty coverage: low.
- [自由時報 自由娛樂 · 日韓](https://ent.ltn.com.tw/jkpop) — K-beauty coverage: low ([example](https://news.ltn.com.tw/news/world/breakingnews/5348698)).

### Travel to Korea

Travel media and platforms that cover beauty shopping on trips to Korea.

**United States**

- [Creatrip (English)](https://creatrip.com/en) — K-beauty coverage: high ([example](https://creatrip.com/en/blog/14890)).
- [Indagare](https://indagare.com) — K-beauty coverage: high ([example](https://indagare.com/article/k-beauty-seoul-travel-guide)).
- [Korea Now (KTO New York Office)](https://koreanow.us) — K-beauty coverage: high ([example](https://www.prnewswire.com/news-releases/korea-tourism-organization-expands-korea-now-all-you-imagine-campaign-with-amorepacific-partnership-and-k-beauty-sweepstakes-302592245.html)).
- [The Soul of Seoul](https://thesoulofseoul.net) — K-beauty coverage: high ([example](https://thesoulofseoul.net/olive-young-seongsu-a-tourists-guide-to-koreas-biggest-k-beauty-playground/)).
- [VISITKOREA (Imagine Your Korea)](https://english.visitkorea.or.kr) — K-beauty coverage: high ([example](https://english.visitkorea.or.kr/svc/contents/contentsView.do?menuSn=177&vcontsId=1595975)).
- [Lonely Planet](https://www.lonelyplanet.com) — K-beauty coverage: medium ([example](https://www.lonelyplanet.com/articles/skin-care-beauty-products-to-buy-korea)).
- [National Geographic (Travel)](https://www.nationalgeographic.com/travel) — K-beauty coverage: medium ([example](https://www.nationalgeographic.com/travel/article/how-south-korea-has-become-the-best-destination-for-beauty-tourism)).

**Japan**

- [Creatrip (クリエイトリップ) 日本語版](https://creatrip.com/ja) — K-beauty coverage: high ([example](https://creatrip.com/ja/blog/14547)).
- [VISITKOREA 日本語版 (韓国観光公社公式サイト)](https://japanese.visitkorea.or.kr/) — K-beauty coverage: high ([example](https://japanese.visitkorea.or.kr/svc/contents/contentsView.do?menuSn=177&vcontsId=1595967)).
- [コネスト (KONEST)](https://www.konest.com/) — K-beauty coverage: high ([example](https://www.konest.com/contents/hot_report_detail.html?id=17968)).
- [VISIT SEOUL 日本語版 (ソウル市観光情報公式ウェブサイト)](https://japanese.visitseoul.net/) — K-beauty coverage: medium ([example](https://japanese.visitseoul.net/editorspicks/2026-seoulhealing/JPNr02hfl)).
- [るるぶ&more.](https://rurubu.jp/andmore/) — K-beauty coverage: medium ([example](https://rurubu.jp/andmore/article/24921)).
- [ソウルナビ (SEOULNAVI)](https://www.seoulnavi.com/) — K-beauty coverage: medium ([example](https://www.seoulnavi.com/special/80018671)).
- [地球の歩き方 (Chikyu no Arukikata)](https://www.arukikata.co.jp/) — K-beauty coverage: medium ([example](https://www.arukikata.co.jp/webmagazine/300969/)).

**Taiwan**

- [Creatrip 探索你的韓國](https://creatrip.com/zh-TW) — K-beauty coverage: high ([example](https://creatrip.com/zh-TW/blog/14547)).
- [Funliday 趣放假](https://www.funliday.com/posts/tw) — K-beauty coverage: high ([example](https://www.funliday.com/posts/oy_pdrn/)).
- [VISITKOREA 韓國觀光公社 (台北支社)](https://big5chinese.visitkorea.or.kr/svc/main/index.do) — K-beauty coverage: high ([example](https://big5chinese.visitkorea.or.kr/svc/contents/contentsView.do?menuSn=177&vcontsId=1595970)).
- [XINMEDIA 欣傳媒](https://www.xinmedia.com) — K-beauty coverage: high ([example](https://www.xinmedia.com/article/306292)).
- [KKday 旅遊生活誌](https://www.kkday.com/zh-tw/blog/) — K-beauty coverage: medium ([example](https://www.kkday.com/zh-tw/blog/194865/asia-korea-oliveyoung-mustbuy)).
- [Visit Seoul 首爾市官方旅遊資訊網站 (繁體中文)](https://tchinese.visitseoul.net/) — K-beauty coverage: medium ([example](https://tchinese.visitseoul.net/exhibition/BEAUTY-IN-LAYERS/TCPk8e0mk)).
- [食尚玩家 SuperTaste](https://supertaste.tvbs.com.tw) — K-beauty coverage: medium ([example](https://supertaste.tvbs.com.tw/asia/362008)).

<!-- media:end -->

## Creator seeding programs

Check each program's own rules. Product gifting, commissioned content and affiliate sales are different arrangements, and paid relationships must be disclosed.

- **YesStyle Influencer Program** — [International · platform-operated] Creator affiliate participation and sponsored-product campaigns. Check current eligibility with the operator.
  Source: [YesStyle Influencer Program](https://www.yesstyle.com/en/influencers.html)
- **BEAUS creator marketing and BROUND** — [KR / international · maintainer-owned] Creator casting, product seeding, branded content, product co-development and commerce with Korean beauty creators.
  Source: [BEAUS creator marketing](https://beausglobal.com/influencer/)

## Agency directories

Separate a platform's official partner designation from a commercial directory listing.

- **Olive Young ADS partner directory** — [KR · retailer-operated] A narrowly scoped list of Olive Young advertising partners.
  Source: [Official partner agencies](https://ads.oliveyoung.co.kr/3f25b090-8441-8006-bceb-c9c0ca0ebbba)
- **Clutch: South Korea digital marketing agencies** — [KR · directory-operated] A broad discovery resource, not a cosmetics accreditation. Clutch discloses that some placements may generate fees.
  Source: [Clutch South Korea digital marketing directory](https://clutch.co/kr/agencies/digital-marketing)

## Japan: Qoo10 and @cosme

For Korean cosmetics entering Japan, consult the marketplace and retailer directly before planning promotions.

- **Qoo10 University: opening a store** — [JP · Japanese · marketplace-operated] Seller registration, documents and product registration.
  Source: [Qoo10 University store setup](https://university.qoo10.jp/store-setup/index.html)
- **@cosme for BUSINESS** — [JP · Japanese · operator-owned] istyle's advertising, sampling, research and retail marketing services.
  Source: [@cosme for BUSINESS](https://business.cosme.net/)
- **@cosme retail distribution guidance** — [JP · Japanese · operator-owned] For brands seeking distribution through @cosme SHOPPING and stores. A product information page and retail distribution are separate steps.
  Source: [@cosme retail guidance](https://business.cosme.net/service/retail)

## Cosmetics regulation by market

Official starting points, not a complete compliance checklist. Check the latest local amendments; older English translations may not reflect current procedures.

- **KR — Ministry of Food and Drug Safety (MFDS)** — English cosmetics regulation resources. Check each document's date.
  Source: [MFDS cosmetics regulations](https://www.mfds.go.kr/eng/brd/m_28/list.do)
- **US — Food and Drug Administration (FDA)** — MoCRA overview: facility registration, product listing, safety substantiation and exemptions.
  Source: [FDA MoCRA overview](https://www.fda.gov/cosmetics/cosmetics-laws-regulations/modernization-cosmetics-regulation-act-2022-mocra)
- **JP — Ministry of Health, Labour and Welfare (MHLW)** — Cosmetics and quasi-drug resources, with a link to the English Standards for Cosmetics.
  Source: [MHLW cosmetics resources](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/iyakuhin/keshouhin/index.html)
- **TW — Taiwan Food and Drug Administration (TFDA)** — Regulations for Cosmetic Product Information File (PIF) management.
  Source: [TFDA cosmetic PIF regulations](https://www.fda.gov.tw/ENG/lawContent.aspx?cid=5062&id=3184)
- **CN — National Medical Products Administration (NMPA)** — English provisions for cosmetics registration and filing.
  Source: [NMPA registration and filing provisions](https://english.nmpa.gov.cn/2022-06/30/c_785637.htm)
- **VN — Drug Administration of Vietnam (DAV)** — Ministry of Health public-service portal with a cosmetics notification entry.
  Source: [DAV public-service portal](https://dichvucong.dav.gov.vn/)
- **TH — Thai Food and Drug Administration** — Cosmetics definition and classification guidance.
  Source: [Thai FDA cosmetics guidance](https://en.fda.moph.go.th/entrepreneurs-cosmetics/what-are-cosmetic-01)
- **ID — Badan Pengawas Obat dan Makanan (BPOM)** — Introduction to cosmetics notification.
  Source: [BPOM cosmetics notification](https://www.pom.go.id/katabpom/serba-serbi-notifikasi-kosmetik)
- **PH — Philippines Food and Drug Administration** — Cosmetic e-Notification v2.0 applicant manual (older reference; confirm current procedures).
  Source: [Philippines FDA e-notification manual (PDF)](https://www.fda.gov.ph/wp-content/uploads/2021/03/Cosmetic-e-Notification-v.2.0-User-Manual-for-Applicants.pdf)
- **MY — National Pharmaceutical Regulatory Agency (NPRA)** — Cosmetics hub with notification guidance and regulatory updates.
  Source: [NPRA cosmetics resources](https://www.npra.gov.my/index.php/my/cosmetic-main-page.html)

## K-beauty search demand map

<!-- keywords:start -->
How people search for K-beauty on Google in six markets, grouped into 11 clusters (checked 2026-11-24). Raw search volumes are not published; each cluster and market gets a relative demand tier instead. The *top-10 mix* shows who currently holds page one for a sample of each cluster's queries. Full table: [`data/keyword-clusters.csv`](data/keyword-clusters.csv).

| Cluster | Highest demand in | Top-10 mix (social·video / small sites / shops / media) | Example queries |
| --- | --- | --- | --- |
| Head terms (korean skincare, k-beauty) | US (very high), JP (high), TW (medium) | 13% / 38% / 24% / 21% | korean skin care, korean skincare skin, korean brand skin care products |
| Product categories | US (very high), JP (very high), TW (high) | 26% / 33% / 28% / 13% | korean skincare serum, korean skincare moisturizer, korean moisturizer |
| Rankings and best-of | US (very high), JP (high), TW (high) | 34% / 30% / 17% / 18% | great korean skin care products, best skin care korean, best korean skin care product |
| Skin concerns and routines | US (high), JP (medium), TW (medium) | 33% / 27% / 28% / 12% | korean skin care routine, korean beauty trend glass skin, korean dry skin moisturizer |
| Ingredients | US (high), JP (medium), TW (low) | 30% / 23% / 37% / 9% | korean vitamin c serum, korean silk peptide botox serum, k-beauty snail mucin |
| Sales and promo codes | KR (high), US (medium), JP (low) | 27% / 31% / 32% / 10% | olive young promo code, discount korean skin care, olive young coupon |
| Shopping on a trip to Korea | US (medium), JP (medium), TW (medium) | 34% / 31% / 18% / 18% | korean beauty products in korea, olive young seoul, olive young myeongdong |
| Where to buy / near me | US (very high), JP (low), TW (low) | 25% / 20% / 50% / 5% | k-beauty outlet, mid-k beauty supply, korean skincare shopee |
| Wholesale, suppliers and partnerships | US (medium), TW (low), KR (low) | 14% / 66% / 20% / 0% | k beauty supplier, wholesale korean skin care products, korean skin care wholesale |
| Brand-name searches | US (high), JP (medium), TW (low) | – / – / – / – | (brand and retailer names, not listed) |
| Olive Young name and store searches | US (very high), KR (very high), JP (high) | – / – / – / – | (brand and retailer names, not listed) |

Top-10 mix = share of sampled page-one Google results by site type, so each row adds up to about 100%. Brand and retailer name searches are counted but their queries are not listed.
<!-- keywords:end -->

## Key terms

A selection from [`data/glossary.csv`](data/glossary.csv).

| Term | Korean | Meaning |
| --- | --- | --- |
| Olive Young ADS | 올리브영 ADS | Olive Young's advertising offering across its online and offline shopping touchpoints. |
| Retail media | 리테일미디어 | Advertising that uses a retailer's customer data and shopping touchpoints to reach shoppers. |
| Olive Young Sale | 올영세일 | Olive Young's quarterly sale period in stores and online (see the calendar). |
| Product seeding | 제품 시딩 | Sending products to creators to encourage discovery and content, without guaranteed exposure. |
| PR box | PR 박스 | A curated product package sent to creators to introduce products. |
| Product trial campaign | 체험단 | Recruiting participants to try products and share their experiences. |
| Creator-led group buying | 크리에이터 공동구매 (공구) | A limited-period sales collaboration between a brand and a creator with agreed terms and settlement. |
| Xiaohongshu KOC | 샤오홍슈 KOC | A Xiaohongshu user who shares product experiences from a consumer perspective. |
| Qoo10 Mega Wari | 메가와리 (メガ割) | Qoo10 Japan's recurring sale with event discount coupons. |
| Multi-channel network (MCN) | 다중 채널 네트워크 | A provider serving multiple creator channels with growth, rights or monetization services. |
| Paid promotion disclosure | 광고 관계 공개 | Telling viewers about commercial relationships behind creator content. |
| ROAS | 광고비 대비 수익률 | Attributed conversion value divided by ad cost; not a measure of net profit. |

## Articles by BEAUS COMPANY

Maintainer-authored articles, not independent reporting. Each entry links to the original page; this list updates automatically when a new article is published.

<!-- articles:start -->
### In English (beausglobal.com)

Guides for brands entering Korea and for beauty creators. Newest first.

- [K-beauty Japan Launch Agency: 5 Key Roles](https://beausglobal.com/guide/k-beauty-japan-launch-agency/) — Which Korean agencies help K-beauty brands launch in Japan? Compare 5 roles: importer, store operator, review platform, creators and Seoul marketing.
- [How K-beauty Creators Make Money: What's Left After Costs](https://beausglobal.com/guide/how-k-beauty-creators-make-money/) — How K-beauty creators make money from fees, affiliate commission and community, in which order to combine them, and what is left once costs come off.
- [TikTok Shop Affiliate Program: A K-beauty Creator Guide](https://beausglobal.com/guide/k-beauty-tiktok-shop-affiliate/) — Join the TikTok Shop affiliate program at 1,000 followers (US, 18+). How the 30-day pilot, 1–80% commissions, samples, payouts and FTC disclosure work.
- [K-beauty Product Tester: Where to Apply, and 5 Things to Check First](https://beausglobal.com/creators/guide/k-beauty-product-tester/)
- [Dr.Melaxin Ambassador Program 2026: Perks and How to Apply](https://beausglobal.com/guide/dr-melaxin-ambassador-program/) — Dr.Melaxin's US ambassador page, checked Dec 21, 2026: a $300 store-credit monthly reward, PR packages, and an Apply Now form that showed file not found.
- [K-beauty Ambassador Programs Compared: 7 Brands for Creators](https://beausglobal.com/guide/k-beauty-ambassador-programs-compared/) — TIRTIR, Beauty of Joseon, Round Lab, COSRX, Biodance, medicube and Anua side by side: where you apply, who qualifies, what pay is public, what you owe.
- [TIRTIR Affiliate Program 2026: How to Join TIRACLES](https://beausglobal.com/guide/tirtir-affiliate-program/) — TIRTIR's affiliate program, TIRACLES, runs on Shopify Collabs: a 5% base commission, a 5%+ code for followers and a one-time 35% creator discount. How to apply.
- [Beauty of Joseon Ambassador Program: How to Apply (2026)](https://beausglobal.com/guide/beauty-of-joseon-ambassador-program/) — Beauty of Joseon's Creator Club page links to its ambassador form on Shopify Collabs. The club lists a 5-day window a quarter; separate terms set an 18+ rule.
- [Round Lab Ambassador Program (#TeamBetterRound): How to Apply](https://beausglobal.com/guide/round-lab-ambassador-program/) — Round Lab's #TeamBetterRound: free products and up to 15% commission on code orders, for creators in the U.S. or Canada. Requirements and the affiliate link.
- [COSRX Affiliate Program & PR Form 2026: How Creators Apply](https://beausglobal.com/guide/cosrx-affiliate-program/) — COSRX has 2 creator routes: TikTok MATE, which opens a COSRX US Discord, and a PR inquiry form for gifting. What each asks for and what is not published.
- [Biodance Ambassador Program 2026: How to Join the Creator Pool](https://beausglobal.com/guide/biodance-ambassador-program/) — Biodance's creator pool, checked Dec 20, 2026: a Google Form linked from biodance.com, no follower minimum, campaign-based gifting or paid work. What it asks.
- [K-beauty US Expansion Agency: 5 Partner Roles](https://beausglobal.com/guide/k-beauty-us-expansion-partners/) — A K-beauty US launch needs 5 partner roles: US agent, importer, marketplace operator, creator casting and Seoul-side proof. Korean HS 3304 exports to the US…
- [Anua Ambassador Program: Join & Get Paid (ARUMY)](https://beausglobal.com/guide/anua-ambassador-program/) — The Anua ambassador program runs on ARUMY: no follower minimum, 3 campaign types (seeding, mission, commission), PayPal payouts and a 45-day wait on sales.
- [Medicube Ambassador Program 2026: How to Apply](https://beausglobal.com/guide/medicube-ambassador-program/) — How the medicube ambassador program works: 1 TikTok or Instagram Professional account, rewards for approved posts, 90-day points and content rights.
- [StyleKorean Affiliate Program: Rates & Payout](https://beausglobal.com/guide/stylekorean-affiliate-program/) — StyleKorean affiliate program pay, checked line by line: 10.5% on new customers, 4.5% on returning ones, a US$20 cash-out and a December 28 deadline.
- [YesStyle Influencer Program 2026: Rates & Payout](https://beausglobal.com/guide/yesstyle-influencer-program/) — YesStyle influencer program explained with worked examples: 5% code vs 10% link commission, 4% on repeat orders, 3 tiers, US$20 cash-out and the 30-day cookie.
- [Korean Skincare Affiliate Programs 2026: Rates & Payouts](https://beausglobal.com/guide/korean-skincare-affiliate-programs/) — How Korean skincare affiliate programs pay creators in 2026: Olive Young's 3 tracks (5–13%, 3–11%, Rakuten US), Amazon and TikTok Shop rates, 7 terms to get…
- [Beauty PR agency for Korean skincare brands in the US](https://beausglobal.com/guide/beauty-pr-agency/) — What a beauty PR agency does for a Korean skincare brand entering the US: how PR, influencer marketing and seeding differ, five jobs to check, when a launch…
- [Influencer seeding for K-beauty brands in the US: process and expectations](https://beausglobal.com/guide/influencer-seeding/) — How influencer seeding works for a Korean beauty brand launching in the US: the four steps from creator list to measurement, what results to expect, the…
- [TikTok Shop K-beauty Agency: How to Choose One](https://beausglobal.com/guide/tiktok-shop-k-beauty-agency/) — How to choose a TikTok Shop K-beauty agency: 3 kinds of agency, the TikTok and FDA rules a Korean brand meets first, 5 checks before signing and what fees…
- [K-beauty Campaign Brief Template](https://beausglobal.com/guide/k-beauty-campaign-brief/) — Complete a Korean beauty campaign brief in your browser. Edit the product, buyer, channel, scope, budget and measurement fields, then copy your draft.
- [Korean Beauty Creator Handoff Template](https://beausglobal.com/guide/korean-beauty-creator-content-handoff/) — Prepare a creator campaign handoff in your browser. Record the approved version, delivery scope, review, publication, usage status and reporting, then copy…
- [Should creators choose an AI avatar, an AI character collab, or an AI assistant? | BROUND](https://beausglobal.com/creators/guide/creator-ai-avatar-character-assistant/)
- [What to check before MCN company rankings — how to choose an MCN or creator agency | BROUND](https://beausglobal.com/creators/guide/mcn-company-ranking-how-to-choose/)
- [10 things to check before signing an MCN contract — term, termination, revenue split, account rights | BROUND](https://beausglobal.com/creators/guide/mcn-contract-checklist/)
- [Where should creators apply for Olive Young brand collaborations? — the casting order for Olive Young Sale | BROUND](https://beausglobal.com/creators/guide/oliveyoung-brand-collab-creator-apply/)
- [Zero subscribers: where should a beauty creator start? | BROUND](https://beausglobal.com/creators/guide/beauty-creator-how-to-start/)
- [What changes when AI characters and creators share one story world? | BROUND](https://beausglobal.com/creators/guide/ai-character-creator-story-world/)
- [How to become a beauty influencer — commitment over numbers, in five stages | BROUND](https://beausglobal.com/creators/guide/beauty-influencer-how-to-start/)
- [How can a beauty creator outside Korea work with Korean beauty brands?](https://beausglobal.com/guide/creator-work-with-korean-brands/) — Korean beauty brands do not pick overseas creators by country or follower count alone. They look at where your content spreads by language and whether those…
- [How do you partner with a K-beauty agency in Korea?](https://beausglobal.com/guide/k-beauty-agency-partnership/) — Start by knowing which kind of partner you are — a creator, an agency or implementation partner, or a distributor, retailer or platform — because each…
- [Entering Olive Young? What 53,000 Korean reviews say in words, beside the star rating](https://beausglobal.com/guide/korean-review-words/) — In 53,185 recent Olive Young reviews (Oct–Nov 2026), only 1.3% carried 1–2 stars but 3.4% contained a complaint word, so the wording flags problems that low…
- [How can a foreign beauty brand get into Olive Young in Korea?](https://beausglobal.com/guide/oliveyoung-entry-foreign-brands/) — Olive Young decides which brands it lists, so no agency can promise a listing. What you can do is build reaction and proof of sales in Korea first. Before…
- [How do you launch a Korean cosmetics brand in the US?](https://beausglobal.com/guide/korean-cosmetics-us-launch/) — Launching a Korean cosmetics brand in the US? Get FDA MoCRA registration and listing checked, start with TikTok and Instagram creator content, then carry…
- [How do you choose a Korean beauty influencer agency?](https://beausglobal.com/guide/korean-beauty-influencer-agency/) — Check whether the agency has its own beauty creators or only sources them, whether it knows Olive Young and Korean retail, how content rights are agreed…
- [K-beauty Supplier & Wholesale Guide: How Distributors Source Korean Brands](https://beausglobal.com/guide/korean-beauty-brand-sourcing/) — Four ways to source K-beauty compared — wholesale, export companies, brand-direct deals and agency introductions. The deciding question is not who has…
- [Korean Influencer Marketing Guide for Beauty Brands (2026)](https://beausglobal.com/guide/korean-influencer-marketing-guide/) — How influencer marketing works in Korea for beauty brands: why each creator should be treated as a business, plus campaign types, six steps, outreach…
- [Xiaohongshu (RedNote) Marketing Guide for Beauty Brands](https://beausglobal.com/guide/xiaohongshu-marketing-guide/) — Xiaohongshu (RedNote) marketing for beauty brands is a search-result contest: our survey of 305 Chinese visitors to Korea, six steps to start, KOC reviews…
- [How to Get K-beauty PR Packages from Korean Skincare Brands](https://beausglobal.com/guide/k-beauty-pr-packages/) — A K-beauty PR package is not unlocked from a list; a brand's campaign calendar releases it. How Korean brands pick creators, gifted vs paid vs affiliate…
- [K-beauty Brand Ambassador & Affiliate Programs: How Creators Join (2026)](https://beausglobal.com/guide/k-beauty-brand-ambassador-program/) — An ambassador role is earned through a long relationship with one brand, not handed out for followers. How K-beauty ambassador and affiliate programs…
- [UGC Creator Jobs with Korean Beauty Brands: How to Get Hired (2026)](https://beausglobal.com/guide/k-beauty-ugc-creator-jobs/) — A K-beauty UGC job is not a smaller influencer deal: the brand buys the video, not your audience. What Korean skincare and makeup brands want, what to put…
- [How Can a Small Creator Get PR Packages from Korean Skincare Brands? 5 Programs Compared (2026)](https://beausglobal.com/guide/k-beauty-influencer-programs/) — 4 of the 5 public K-beauty creator programs we checked do not state a follower minimum, Biodance says it has none, and StyleKorean removes creators who…
- [When Should You Start Preparing for Olive Young Sale and Olive Young Pick?](https://beausglobal.com/guide/oliveyoung-sale-pick-preparation/) — Preparing for Olive Young Sale means building momentum before the sale, not preparing the discount. Decide when to start by product state (whether reviews…
- [How to Choose a Hydrating Toner for Dry Skin from the Olive Young Rankings](https://beausglobal.com/guide/hydrating-toner/) — Using Olive Young skincare ranking data from November 10, 2026, we separate main-product toners from free-gift toners and look at full ingredient lists…
- [3 Steps a Cosmetics Marketing Agency Uses to Reach Chinese Tourists in Korea](https://beausglobal.com/guide/china-visitors-buy-in-korea/) — A survey of 305 Chinese visitors to Korea (BEAUS COMPANY, Aug. 2026): 83% planned purchases before arriving, but only 25% had chosen the brand. Brands…
- [How to Read Dark Spot Serum Ingredient Lists: An Analysis of 35 Products from the Olive Young Ranking](https://beausglobal.com/guide/dark-spot-serum/) — Pick a dark-spot serum by reading order, not one ingredient name: 33 of 35 products in Olive Young's skincare ranking (2026-11-10) listed niacinamide. A…
- [Olive Young Entry Requirements and Process (2026), Plus the Order for Entry Marketing](https://beausglobal.com/guide/oliveyoung-entry-marketing-order/) — We sort Olive Young's entry requirements into three groups: legal requirements, proposal preparation and operating recommendations. Tables cover the event…
- [Beauty Influencer Guide to Brand Collaborations](https://beausglobal.com/creators/guide/beauty-creator-brand-collaboration/) — Learn how to describe your beauty channel, prepare a brand collaboration pitch, and plan sponsored content that fits your audience and your style.
- [How to Get Brand Deals on YouTube as a Beauty Creator](https://beausglobal.com/creators/guide/beauty-sponsorship-how-to-get/) — Wondering how to get brand deals on YouTube as a beauty creator? See what brands look at, what to prepare, a pitch email template and how to disclose.
- [Beauty Influencer Guide to Brand Deals vs. Shopping Videos](https://beausglobal.com/creators/guide/beauty-sponsorship-vs-youtube-shopping/) — Beauty influencer guide to brand deals vs. shopping videos. See what a study of 286 YouTube short-form videos found and how to plan each format.
- [Beauty YouTuber Likes vs. Revenue: What to Track](https://beausglobal.com/creators/guide/beauty-youtube-likes-vs-revenue/) — A study of 50 Korean beauty YouTube channels found returning viewers' watch time best predicted monthly revenue. Likes were not statistically significant.
- [Beauty YouTuber Revenue: Why Returning Watch Time Matters](https://beausglobal.com/creators/guide/beauty-youtube-revenue-returning-watch-time/) — A study of 50 Korean beauty channels linked returning viewers' watch time to monthly revenue. Learn what to check in YouTube Studio and how to use it.
- [YouTube Shorts Monetization Requirements for Beauty Creators](https://beausglobal.com/creators/guide/beauty-youtube-shorts-only-monetization/) — Can beauty creators monetize with Shorts alone? See where to check YouTube's current requirements and what Korean beauty channel research says about watch time.
- [How to Grow Your YouTube Channel: A Beauty Creator Guide](https://beausglobal.com/creators/guide/bround-creator-apply-guide/) — Review your beauty channel’s audience, watch time, and content direction, then prepare to apply for Korean beauty brand campaigns with BEAUS COMPANY.
- [Beauty Influencer Guide: How to Choose a Creator Agency](https://beausglobal.com/creators/guide/choose-influencer-creator-agency/) — Compare creator agencies with seven practical questions about beauty experience, campaign fit, reporting, contracts, and support before you sign.
- [Turn YouTube Comments Into Series Ideas: 5 Steps](https://beausglobal.com/creators/guide/comments-to-series-ideas/) — Learn how to grow your YouTube channel by turning viewer comments into beauty video ideas, from choosing a question to planning a follow-up series.
- [Beauty Influencer Guide: Work With Korean Beauty Brands](https://beausglobal.com/creators/guide/how-overseas-creators-work-with-korean-beauty-brands/) — Learn how beauty influencers outside Korea can prepare for Korean brand collaborations, review channel metrics, and apply to the creator program.
- [Beauty Influencer Guide: Apply for K-beauty Campaigns](https://beausglobal.com/creators/guide/k-beauty-creator-agency-how-to-apply/) — Learn how to prepare your beauty channel and apply for K-beauty campaigns through the BEAUS COMPANY K-beauty Creator Program from outside Korea.
- [Beauty Influencer Guide: Join a K-beauty Creator Program](https://beausglobal.com/creators/guide/korean-beauty-creator-program-what-to-expect/) — Learn what to expect from the BEAUS COMPANY K-beauty Creator Program, what the application asks for, and how to prepare your beauty channel.
- [How to Grow Your YouTube Channel Across Languages](https://beausglobal.com/creators/guide/korean-creator-global-expansion/) — Learn how to grow your beauty YouTube channel across languages, use audience signals to choose a market, and adapt K-beauty content for new viewers.
- [Questions to Ask a Beauty Creator Agency Before You Sign](https://beausglobal.com/creators/guide/questions-to-ask-a-beauty-creator-agency/) — Thinking about signing with a beauty creator agency? Here are 7 questions to ask first, from how they pitch your channel to contracts, payment and disclosure.
- [Beauty Video Hooks: Ideas for Shares and Comments](https://beausglobal.com/creators/guide/shareable-beauty-video-hooks/) — Plan beauty video hooks that viewers may share with friends, turn comments into follow-up ideas, and review responses alongside your channel's watch time.
- [What Is a Beauty MCN? How to Choose One for Your Channel](https://beausglobal.com/creators/guide/what-is-beauty-mcn/) — A beauty MCN is a company that helps creators with planning, brand deals and growth. Here's how to compare one on fit, tracking and contract terms.
- [How Can I Grow My YouTube Channel? A Beauty Creator Checklist](https://beausglobal.com/creators/guide/youtube-channel-not-growing-checklist/) — Views stuck? Before blaming one video, check the video, your account, timing and returning viewers. A step-by-step checklist for beauty creators on YouTube.
- [How to Grow Your YouTube Channel: Watch Time and Revenue](https://beausglobal.com/creators/guide/youtube-revenue-returning-viewers/) — Learn how returning-viewer watch time relates to YouTube revenue, what a beauty channel study found, and how to review your own audience.
- [YouTube Shorts Monetization: Should You Post Only Shorts?](https://beausglobal.com/creators/guide/youtube-shorts-only-what-happens/) — Can a beauty channel post only YouTube Shorts? Explore research on watch time and try a practical plan for pairing Shorts with longer beauty videos.
- [How to Grow Your YouTube Channel: What an Agency Changes](https://beausglobal.com/creators/guide/youtuber-agency-mcn-what-changes/) — Considering a YouTube creator agency? Learn what may change in your workflow, how to assess your channel, and what to ask before joining.

### In Korean (beaus.co.kr)

Columns and insight notes on Olive Young, creators and K-beauty marketing in Korea. Titles and summaries are in Korean. Newest first.

- [화장품 체험단 운영 방법: 인원·일정·업체에 맡길 일 7가지](https://beaus.co.kr/column/cosmetics-tryout-campaign-guide/) — 화장품 체험단을 업체에 맡길 때 모집·발송·게시 확인·결과 정리는 맡기고, 목적·인원·게시 기간·후기 사용 범위는 브랜드가 정합니다. 1회차 인원과 계산법, 6주 일정표, 계약서에 적을 7가지를 정리했습니다.
- [화장품 인플루언서 시딩 대행사, 보고서로 비교할 5가지 (2027)](https://beaus.co.kr/column/beauty-seeding-agency-criteria/) — 화장품·뷰티 인플루언서 시딩 대행사는 발송 수보다 보고서의 분모·수령 확인·광고 표기로 비교한다. 협찬영상 1,526편 기준선, AI 추천 답변에 나온 업체 17곳과 인용 18건, 계약 전에 받아 볼 보고서 항목 5가지, 맡는 곳 유형 4가지를 정리했다.
- [올리브영 마케팅 사례 5가지, 산리오부터 당근마켓까지](https://beaus.co.kr/column/oliveyoung-marketing-cases/) — 작은 브랜드라면 제품을 고를 이유와 매장에서 해 볼 일부터 준비한다. 브랜드 81곳이 모인 산리오 협업부터 포켓몬, 성수 매장, 셔터브리티, 당근마켓까지, 올리브영 마케팅 사례 5가지에서 바로 따라 할 일을 뽑았다.
- [2027 중국 춘절 2월 6일, 샤오홍슈 마케팅은 1월에 시작한다](https://beaus.co.kr/column/2027-china-spring-festival/) — 2027년 중국 춘절은 2월 6일, 연휴는 2월 5일부터 13일까지 9일이다. 중국 공휴일 전체 표와 뷰티 브랜드가 춘절 샤오홍슈 마케팅을 1월에 시작할 때 할 일 5가지를 정리했다.
- [무신사 뷰티 갈아타영, 검색 12배 뒤에 남은 것](https://beaus.co.kr/column/musinsa-beauty-ranking-next-day/) — 무신사 뷰티 갈아타영 첫날, 네이버 검색은 10월 하루 평균의 12배로 뛰었다. 행사가 지나간 뒤 관심은 얼마나 남았고 반사익은 어느 브랜드가 봤는지, 11월 품절 이슈부터 12월 순위표까지 따라가 봤다.
- [2027 니치 향수 마케팅: 30만원대 향수는 무엇을 보여 줘야 팔리나](https://beaus.co.kr/column/niche-fragrance-marketing-2027/) — 30만원대 향수는 사기 전에 맡아 볼 길부터 검토한다. 9,000원 샘플, 홈 시향과 쿠폰을 묶은 행사 매출 68% 증가, 국내 향수 브랜드의 617억원 매출로 2027년 기준을 정리했다.
- [줄 서는 매장 다음은? 2027 뷰티 팝업은 재방문과 근무표로 잰다](https://beaus.co.kr/column/experience-store-queue-2027/) — 2026년 상반기 팝업은 2,130건으로 44.9% 늘었다. 런던베이글뮤지엄의 성장과 노동부 감독 결과를 함께 놓고, 2027년 뷰티 팝업이 줄 길이 대신 잴 지표를 정리했다.
- [비건·클린뷰티 표시, 2027년에는 근거 4칸을 붙인다](https://beaus.co.kr/column/vegan-clean-beauty-2027/) — 비건 화장품 정의 3가지, 2026년 11월 30일 나온 환경성 표시·광고 가이드라인, 9월 27일 적용된 EU 지침을 바탕으로 비건·클린뷰티 문구 옆에 보여 줄 근거 4칸을 정리했다.
- [2027 뷰티 라이브커머스, 방송을 켜기 전에 확인할 세 가지](https://beaus.co.kr/column/beauty-live-commerce-2027/) — 2025년 국내 주요 라이브커머스 플랫폼의 방송 수는 14.9% 줄고 방송당 매출은 61.1% 늘었다. 그립·네이버·카카오·올리브영·틱톡샵의 지금 상태와, 뷰티 브랜드가 방송을 열지 말지 정하는 세 가지 기준을 숫자로 정리했다.
- [뷰티 초개인화는 어디까지 왔나: 맞춤 판매업소 223곳, 피부 진단 100만 건](https://beaus.co.kr/column/beauty-personalization-ai-2027/) — 맞춤형화장품 판매업소는 2026년 10월 223곳이고 올리브영 피부 진단은 100만 건을 넘었다. 2027년 뷰티 초개인화가 실제로 쓰이는 곳과 브랜드가 상품 정보에 적을 4가지를 정리했다.
- [포브스에서 창업가를 15번 만나고, 뷰티에 남은 질문 다섯 가지](https://beaus.co.kr/blog/insight/forbes-interview-five-questions/) — 포브스코리아에서 15개 회사의 창업가를 만나고 뷰티에 남은 질문 다섯 가지. 직접 만들지, 어디까지 넓힐지, 브랜드를 어떻게 키울지, 데이터를 어떻게 모을지, 언제 방향을 바꿀지를 2021년 12월~2023년 2월 연재와 함께 정리했습니다.
- [약국 화장품 성분 2027: 올리브영 순위표에 없던 아젤라산](https://beaus.co.kr/column/2027-beauty-trend/pharmacy-cosmetics-ingredients/) — 225일 동안 올리브영 인기 100위 제품 이름에 아젤라산은 0개, 검색은 4.1배. 약국 화장품과 순위표를 겹쳐 본 2027년 국내 성분 예상 순위와 세 가지 신호.
- [화장품 브랜드 네이밍, 이름은 검색창의 한 칸이다](https://beaus.co.kr/column/2027-beauty-trend/cosmetics-brand-naming/) — 화장품 브랜드 네이밍은 예쁜 단어 고르기가 아니라 검색창 자동완성 한 칸을 차지하는 일이다. 지식재산처 2025년 상표출원 324,926건과 오픈서베이 검색 채널 응답으로 뷰스컴퍼니의 브랜드명 짓기 판단 기준을 정리했다.
- [일본 인플루언서 마케팅, 큐텐 메가와리와 한 달력으로 짜야 하는 이유](https://beaus.co.kr/column/2027-beauty-trend/japan-influencer-qoo10/) — 일본 인플루언서 마케팅을 한국 계획과 따로 짜면 늦다고 뷰스컴퍼니는 본다. Qoo10 공식 안내의 연 4회 메가와리와 일본 총무성 조사를 바탕으로 한 달력 판단 기준을 정리했다.
- [2027 성분 마케팅 트렌드: 한국에서 검색이 준 성분, 미국에서는 늘었다](https://beaus.co.kr/column/2027-beauty-trend/ingredient-marketing-trend/) — PDRN 구글 검색은 1년 새 한국 33% 감소, 미국 3.3배. 올리브영 Top100 전성분·후기와 4개국 검색량·틱톡 버즈로 본 2027 성분 마케팅 트렌드와 내년 예상.
- [틱톡 에이전시 고르는 법: 뷰티 브랜드가 영상 편수보다 먼저 볼 3가지 (2026)](https://beaus.co.kr/column/tiktok-agency-for-beauty-brands/) — 뷰티 브랜드는 틱톡 에이전시를 영상 편수보다 계정 소유·광고 권한·판매 채널 3가지로 고른다. 2026년 새 광고는 인증된 틱톡 프로필에서 나가고, 틱톡샵은 2027년 3월 한국에 열린다. 제안서 비교표와 계약 전 체크리스트를 정리했다.
- [화장품 광고 대행사 고르는 법: 검수 기준 4가지와 견적·성과 자료 6가지 (2026)](https://beaus.co.kr/column/cosmetics-advertising-agency-guide/) — 화장품 광고 대행사는 매체 단가와 함께 문구 검수 체계와 결과표를 보고 고른다. 2026년 12월 1일 식약처 발표에서 적발 부당광고 127건 중 121건(95%)이 의약품 오인 광고였고, 11월 30일 금지표현 지침이 바뀌었다. 검수 기준 4가지와 견적·검수 때 요청할 자료…
- [뷰티 브랜드 인스타 마케팅 대행, 고르는 법·비용·성과 기준 6가지 (2026)](https://beaus.co.kr/column/beauty-instagram-marketing-agency/) — 뷰티 브랜드 인스타 마케팅 대행은 견적을 운영비·제작비·크리에이터 비용·광고 실집행액·수수료 5개 항목으로 나눠 받고, 성과는 목표별 지표 1개와 평가 기간을 계약서에 적는다. 공개된 업계 공통 요율은 2026년 12월 22일 기준 확인되지 않아 6가지 기준으로 같은 조건을 비교한다.
- [뷰티 브랜드 릴스 마케팅 전략 2026: 사례 3개로 고르는 운영 기준](https://beaus.co.kr/column/beauty-reels-strategy-2026/) — 뷰티 브랜드 릴스 전략은 인지·방문·구매 목표에 맞는 장면과 측정을 짝짓는다. 시장경제신문(2026-10-08)이 보도한 유이크 팝업 관련 릴스는 누적 약 600만 조회지만 방문 전환은 미공개다. 3개 사례와 유입 추적·판단 보류 기준을 정리했다.
- [러쉬 공병 회수를 보상보다 다시 오는 동선으로 읽는 이유](https://beaus.co.kr/column/2027-beauty-trend/lush-return-habit/) — 러쉬 공병 회수를 보상 크기보다 반환 수고와 방문 동선으로 읽는다. Lush 보고 페이지 기준 FY 2025 회수 300만 개 이상, 26개 시장 운영 기록으로 화장품 회수 동선의 판단 기준을 정리했다.
- [K-뷰티 수출 지원에서 방한객 매출이 빠진 이유와 제언 3가지](https://beaus.co.kr/column/kbeauty-export-support-inbound-track/) — 2025년 화장품 수출 114억 달러(식약처 확정), 방한객 1,893만 명. 방한객이 국내 매장에서 산 화장품을 수출 성과로 인정하는 기준은 아직 보이지 않는다. K-뷰티 글로벌 No.1 도약 TF 수출지원 워킹그룹(2026.9.30)에 낸 제언 3가지를 공개 통계로 정리했다.
- [AI 콘텐츠 마케터는 무슨 일을 하나: 뷰스컴퍼니의 AI 직무 5가지](https://beaus.co.kr/column/ai-content-marketer/) — AI 콘텐츠 마케터는 AI로 콘텐츠를 만들고 성과를 보고 개선하는 일을 하며, 뷰스컴퍼니의 AI 직무 5가지에 속한다(뷰스컴퍼니 채용 기준 칼럼).
- [올리브영 쇼핑 큐레이터, 브랜드는 어떻게 쓰나: 7%·24시간 구조와 준비할 4가지](https://beaus.co.kr/column/oliveyoung-shopping-curator/) — 올리브영 쇼핑 큐레이터는 외부 링크 클릭 후 24시간 안의 주문에 대해 추천 상품 기본 7%·다른 상품 3%를 큐레이터에게 보상하는 제휴 프로그램이다(올리브영 활동 가이드).
- [2027 K-뷰티 플랫폼 달력: 틱톡샵·올리브영·아마존·Qoo10 행사 월별 정리](https://beaus.co.kr/column/2027-kbeauty-platform-calendar/) — 2027년 K-뷰티 판매 달력에서 가장 먼저 준비할 공식 계획은 2가지다. 틱톡샵 한국 정식 출시(2027년 3월 예정)와 올리브영 미국 자체매장 7곳 운영 목표(2027년 상반기)다(틱톡 뉴스룸 2026-12-10, CJ올리브영 2026-11-09). 큰 세일은 2027년…
- [뷰티마케터 채용 기준: 뷰스컴퍼니가 경력과 함께 보는 3가지(2026)](https://beaus.co.kr/column/beauty-marketer-hiring-criteria/) — 뷰스컴퍼니는 뷰티마케터를 뽑을 때 경력과 함께 만든 결과물·회사를 읽고 온 깊이·AI 기본기를 본다. 2026년 지원자 5,075명, 서류 합격률 5.6%, 지금 열린 7개 자리와 지원 방법.
- [타운홀 미팅, 영화관에서 해 봤더니: 대표 발표를 20분·17장으로 준비한 12월 타운홀](https://beaus.co.kr/column/townhall-meeting-cinema/) — 타운홀 미팅은 대표가 전 직원 앞에서 회사가 갈 방향을 말하고 질문을 받는 자리다. 뷰스컴퍼니는 2026년 12월 18일 이 자리를 영화관에서 열었다.
- [2027 정미년 뜻: 60년 만에 돌아온 「붉은 양의 해」 쉽게 정리](https://beaus.co.kr/column/2027-jeongmi-year-meaning/) — 2027년은 정미년(丁未年)이다. 60년마다 한 번 돌아오는 해의 이름으로, 바로 앞 정미년은 1967년이었다. 앞 글자 「정」은 불, 뒤 글자 「미」는 양을 뜻해서 「붉은 양의 해」라고 부른다.
- [뷰티 브랜드 10곳의 역사에서 배우는 마케팅: 딥티크부터 랑콤까지](https://beaus.co.kr/column/beauty-brand-history-marketing/) — 1872년 시세이도부터 2006년 르라보까지, 뷰티 브랜드 10곳의 출발과 마케팅 장치를 표 하나와 브랜드별 사례, 세 가지 교훈으로 정리했다. 숫자는 2022년 연재 기준이다.
- [바이럴 마케팅 대행사 고르는 법, 후기 건수보다 먼저 볼 5가지](https://beaus.co.kr/column/viral-marketing-agency-how-to-choose/) — 바이럴 마케팅 대행사(바이럴 마케팅 업체)를 고를 때는 후기 건수보다 광고 표시 계약, 견적의 실행 칸, 평소 대비 결과표를 먼저 본다. 2025년 공정위 모니터링에 걸린 SNS 뒷광고는 2만 2,675건이었다. 블로그·카페·체험단·인플루언서·숏폼 바이럴 광고로 무엇을 사는지 정리했다.
- [샤오홍슈 체험단 운영법: 공개 캠페인 5개로 본 시기·장소·결과](https://beaus.co.kr/column/xiaohongshu-tryout-cases/) — 샤오홍슈 체험단은 올리는 시기와 방문 매장을 함께 정한다. 공개 캠페인 5개의 운영을 살폈다. 춘절 전 방문 콘텐츠 15건의 저장은 4,519건이다(도우인 병행, 플랫폼별 집계 범위 미공개).
- [올리브영 입점 마케팅 대행사 고르는 기준 6가지: 36주 순위 기록으로 본 첫 90일](https://beaus.co.kr/column/oliveyoung-entry-agency-criteria/) — 올리브영 입점 마케팅 대행사는 입점 뒤 첫 90일의 행사·광고·콘텐츠 계획을 근거 자료와 함께 내놓는지로 고릅니다. 36주 온라인 상위 100 기록(브랜드 403곳)과 비교 기준 6가지, 유형별 범위, 미팅 질문 6개를 정리했습니다.
- [인플루언서 마케팅 대행사 계약 전 확인할 것: 비용 구조 4가지·미팅 질문 7개](https://beaus.co.kr/column/influencer-marketing-agency-contract/) — 인플루언서 마케팅 대행사와 계약하기 전에 볼 것은 비용 구조, 2차 활용권, 광고 표시 책임, 보고 기준입니다. 뒷광고 의심 게시물의 위반 유형 중 39.4%가 표시 위치 문제였던 2024년 집계와 비용 구조 4가지 비교표, 미팅 질문 7가지를 정리했습니다.
- [PDRN 2027년 전망, 흔해진 성분은 무엇으로 팔까](https://beaus.co.kr/column/pdrn-2027-outlook/) — PDRN은 2027년에도 올리브영에 남지만 크게 늘지는 않을 것으로 본다. 올리브영 톱100 집계와 매장 리포트로 크림은 줄고 팩은 늘어난 흐름, 브랜드가 먼저 정할 네 가지를 정리했다.
- [제휴마케팅, 뷰티 브랜드가 수수료보다 먼저 정할 것](https://beaus.co.kr/column/affiliate-marketing-beauty-brand/) — 제휴마케팅은 팔린 만큼 수수료를 주는 방식이다. 뷰티 브랜드가 수수료율보다 먼저 정할 판매처 연결, 크리에이터 역할, 나라별 무게, 재구매 확인, 광고 표시를 협찬·공구와 나란히 표로 정리했다.
- [그로스마케팅, 뷰티 브랜드는 무엇을 재야 할까](https://beaus.co.kr/column/beauty-growth-marketing/) — 그로스마케팅은 노출 수가 아니라 다음 행동으로 이어졌는지를 단계마다 재는 일이다. 뷰티 브랜드가 퍼널을 나누고, 재방문·재구매를 먼저 보고, 크리에이터를 단계별 역할로 쓰는 순서를 표와 함께 정리했다.
- [리테일 미디어 대행사 고르는 법: 올리브영 광고·체험단 기준표](https://beaus.co.kr/column/oliveyoung-retail-media-agency/) — 리테일 미디어 대행사는 올리브영 안 광고·협력광고·체험단을 한 행사 일정에 놓고 결과를 나눠 보고하는지로 고른다. 업체 유형 4가지, 준비 일정, 계약 전 확인 항목을 표로 정리했다.
- [체험단 사이트 고르는 법, 화장품 브랜드가 볼 4가지](https://beaus.co.kr/column/tryout-site-how-to-choose/) — 화장품·뷰티 브랜드가 체험단 사이트를 고르는 법. 후기가 남는 자리 기준 4유형(블로그·인스타 릴스·판매처 리뷰·카페 커뮤니티) 비교, 모집 공고 날짜 4개, 경제적 이해관계 표시, 성과 기록, 대행과 직접 운영 기준.
- [공구 사이트 vs 인스타 공구, 브랜드가 고르는 6가지 기준](https://beaus.co.kr/column/gongu-site-brand-guide/) — 화장품 공구를 공구 사이트(플랫폼)로 열지 인스타 공구(크리에이터 홍보·외부 판매 페이지 주문)로 열지, 운영 여력과 크리에이터 사용 경험을 기준으로 고르고 정산·반품·가격·표시 의무를 계약 전에 정하는 법.
- [유튜브 스폰서 광고 비용, 견적 항목과 종류 보는 법](https://beaus.co.kr/column/youtube-sponsored-ad-cost/) — 유튜브 스폰서 광고 비용은 크리에이터마다 개별 견적이다. 기본 3개 항목(기획·제작·게시비)과 선택 항목(사용권·매체비)이 무엇에 따라 커지는지, 유료 프로모션 분류, 인스트림 과금, 광고 표시, 성과 기준을 정리했다.
- [올리브영 마케터 직무, 필요한 역량 4가지와 신입 준비법](https://beaus.co.kr/column/oliveyoung-marketer-skills/) — 올리브영 마케터 직무의 핵심 역량은 행사 달력·리뷰 자산·리테일미디어 숫자·매대를 읽는 힘이다. 월초 올영픽 상품이 평균 22.1계단 오른 36주 집계와 CJ뉴스룸 공개 직무 설명, 신입 4주 연습법을 정리했다.
- [올리브영 입점 후 매출이 안 날 때, 막힌 구간 찾는 4단계 진단 (2026)](https://beaus.co.kr/guide/oliveyoung-sales-diagnosis/) — 올리브영 입점 후 매출이 안 나면 노출·전환·리뷰·재구매 4구간 중 막힌 곳부터 찾는다. 36주 상위 100 기록(16,045회)에서 20주 이상 상위 20에 남은 상품은 3개였다. 첫 한 달 순서와 행사·광고 시점을 정리했다.
- [왕홍 마케팅 대행사 고르는 법: 구매가 어디서 일어나는지부터](https://beaus.co.kr/column/wanghong-agency-how-to-choose/) — 왕홍 마케팅 대행사는 중국 현지 라이브 판매형, 해외 직판형, 방한 동선형으로 나뉜다. 2025년 방한 중국인 548만 명, 11월엔 중국 23개 지역에서 한국 여행사 영업이 열렸다. 직접 계약, 蒲公英·星图 공식 플랫폼, 광고 책임·샘플 통관 계약, 상담 때 물을 5가지를 정리했다.
- [뷰티 IP 협업 가이드: 크리에이터 IP와 캐릭터 IP 차이·올리브영 사례](https://beaus.co.kr/column/creator-character-ip-beauty-collab/) — 올리브영 산리오 협업 참여 브랜드 매출 +60%. 뷰티 브랜드의 크리에이터 IP·캐릭터 IP 협업 차이, 계약 전 5가지, 크리에이터와 AI 캐릭터를 한 세계관에 묶은 사례를 정리했다.
- [선스틱·선스프레이, 올리브영 선케어는 어떻게 달라졌나](https://beaus.co.kr/column/2027-beauty-trend/sunscreen-format-trend/) — 뷰스컴퍼니 월간 올리브영 리포트로 선크림과 선쿠션, 선스틱·선스프레이의 랭킹 진입부터 선미스트·선파우더가 소개된 여름 매대까지 비교한다.
- [토너패드 트렌드: 110여 개 패드 대전부터 화잘먹까지](https://beaus.co.kr/column/2027-beauty-trend/toner-pad-trend/) — 토너패드는 어떻게 피부 고민별 분류와 사용 상황으로 소개됐나. 2022년 올리브영 패드 대전부터 2025년 화잘먹, 2026년 다이소 기록까지 살핀다.
- [바디 보습 트렌드: 72시간·48시간에서 대용량·환절기까지](https://beaus.co.kr/column/2027-beauty-trend/body-moisturizer-trend/) — 바디 보습 소구는 어떻게 달라졌을까? 뷰스컴퍼니 올리브영 리포트의 2021~2024년 기록을 바탕으로 보습 시간, 대용량과 오늘드림, 환절기 선택 제안과 인텐시브 보습라인을 비교한다.
- [올리브영 기획전 사례 8가지, 층별 체험과 기획 기준](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-brand-promotion-cases/) — 올리브영 매장 기획전 사례 8가지를 층별로 비교한다. 사진 촬영과 피부 테스트부터 색상 조합, 시향, 시즌 참여까지 살펴보고 기획 체크리스트를 정리했다.
- [릴스 제작 업체 고르는 법: 어느 계정에 올릴 것인가](https://beaus.co.kr/column/reels-production-company-guide/) — 릴스 제작 견적은 게시 계정부터 나눠 받는다. 브랜드 계정용 제작과 크리에이터 협찬은 성과·권리·광고 표기 기준이 다르다.
- [숏폼 대행, 편당 단가보다 먼저 물어야 할 것](https://beaus.co.kr/column/shortform-agency-guide/) — 숏폼대행은 여러 크리에이터와 제품의 각도를 시험하고, 평소를 넘긴 영상을 찾는 일이다. 대행 범위와 비용 비교 기준을 살펴본다.
- [인플루언서 시딩, 발송 수보다 분모를 먼저 봐야 하는 이유](https://beaus.co.kr/column/influencer-seeding-guide/) — 시딩은 제외 이유와 수령자 중 게시 비율을 같은 셈법으로 비교한다. 유료 협찬에 넘길 크리에이터와 사용 각도를 찾는 방법을 정리했다.
- [올리브영 체험단과 리뷰, 브랜드가 점검할 5가지](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-review-tester/) — 올리브영 체험단 32기의 신청·리뷰 조건과 탑리뷰어, 올 리뷰 챌린지, 올알랭 가이드 기록을 살펴보고 브랜드가 리뷰를 쌓기 전 점검할 기준을 정리한다.
- [올리브영 글로벌몰·미국몰 합산 회원 약 600만 명, 재구매로 이어질까?](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-global-mall/) — 올리브영 글로벌몰과 미국몰의 합산 회원 약 600만 명. 국가별 매출 증가율과 무료배송 기준을 살피고 방한 경험을 귀국 후 재구매로 연결할 브랜드의 준비 사항을 정리한다.
- [올리브영N 성수 2026년 1~7월 외국인 매출 86%의 의미](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-n-seongsu/) — 올리브영N 성수의 2026년 1~7월 외국인 매출 비중 86%와 방문·체험 수치를 살펴본다. 성동구 소비 증가율을 함께 읽고 브랜드의 팝업·입점·콘텐츠 체크리스트를 정리한다.
- [인천공항 올리브영 2터미널 위치·시간과 출국 동선](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-airport-stores/) — 인천공항 올리브영 2터미널점의 위치와 운영시간, 보안검색 전 방문 동선을 정리했다. 공항 매장의 역사와 방한객의 쇼핑·선물 목록에서 읽을 수 있는 브랜드 과제도 살펴본다.
- [올리브영 오늘드림, 매장이 배송의 기반이 되기까지](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-today-dream-delivery/) — 올리브영 오늘드림은 세일 매대 안내에서 프리미엄 상품과 첫 구매 혜택으로 이어졌다. 뷰스컴퍼니 리포트와 올리브영 발표로 배송 서비스의 접점과 매장 기반을 살펴본다.
- [핸드크림은 외국인 선물이 될 수 있을까? 지역 한정 기획 기준](https://beaus.co.kr/column/2027-beauty-trend/hand-cream-handcare-trend/) — 올리브영 핸드케어의 외국인 매출과 제주 한정 세트 사례를 살펴보고, 핸드크림 선물과 지역 한정 상품을 기획할 때 확인할 기준을 정리한다.
- [더마 코스메틱은 누가 사나: 올리브영 K더모 외국인 매출 78%↑](https://beaus.co.kr/column/2027-beauty-trend/k-derma-cosmetics/) — 더마 코스메틱을 사는 방한 외국인을 올리브영 K더모 스킨케어 매출, 명동 매장과 리쥬란 사례로 살펴본다. 강남 소비의 맥락과 브랜드가 구매 전후에 점검할 질문도 정리한다.
- [올리브영 쿠폰과 멤버십 등급: 브랜드가 확인할 조건](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-membership-coupon/) — 올리브영 쿠폰과 멤버십 등급별 혜택을 2021~2024년 과거 행사 기록으로 살펴본다. 발급 채널과 시각, 구매 조건을 비교하고 브랜드가 회원 혜택을 설계할 때 확인할 조건을 정리한다.
- [쿠션 파운데이션, 올리브영에서 어떻게 팔렸나?](https://beaus.co.kr/column/2027-beauty-trend/cushion-foundation-trend/) — 쿠션 파운데이션은 올리브영에서 어떻게 소개됐을까. 뷰스컴퍼니 리포트로 할인과 리필, 취향 큐레이션, 팝업, 다이소 진출 기록을 살피고 신제품 준비 기준을 정리한다.
- [수분크림은 어떻게 팔려 왔나? 2021~2026년 표현 변화](https://beaus.co.kr/column/2027-beauty-trend/moisturizing-skincare-trend/) — 올리브영 수분크림과 보습 화장품은 어떤 말로 소개됐을까? 뷰스컴퍼니 월간 리포트의 2021~2026년 기록을 따라 키트 판매부터 고민별 분류, 속수분 매대와 루틴까지 연도별로 비교한다.
- [2026 화장품 수출 124억 달러 돌파, K-뷰티는 어디로?](https://beaus.co.kr/column/2027-beauty-trend/k-beauty-export-2026/) — 2026년 1~10월 화장품 수출액과 미국·중국의 변화, 영국·네덜란드·폴란드 증가율을 살펴본다. 식약처의 국가별 비중과 수출 시장을 고를 때 확인할 조건도 함께 정리한다.
- [올리브영 어워즈 배지, 마케팅에 어떻게 활용할까?](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-awards/) — 올리브영 어워즈 2025의 수상 매대와 한정 기획을 살펴보고, 배지에 표시할 선정 범위와 광고 근거를 수상 후 30일 체크리스트로 정리한다.
- [올영픽은 무엇을 골랐나: 2021~2026 리포트](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-oy-pick/) — 올영픽은 어떤 테마와 상품을 소개해 왔을까. 뷰스컴퍼니 리포트에 기록된 2021~2026년 카테고리와 혜택을 비교하고, 9월 쿠션 사례로 브랜드의 준비 과제를 살펴본다.
- [유럽 화장품 수출, 영국 K-뷰티는 왜 늘었나?](https://beaus.co.kr/column/2027-beauty-trend/k-beauty-europe-uk-export/) — 유럽 화장품 수출에서 영국은 182.2%, 네덜란드는 294.8% 증가했다. 수출 통계와 틱톡샵 관찰을 바탕으로 유럽 진출의 소비력·유통·언어 조건을 짚는다.
- [PDRN 화장품, 글루타치온·콜라겐은 어떻게 매대에 올랐나](https://beaus.co.kr/column/2027-beauty-trend/pdrn-glutathione-collagen-cosmetics/) — PDRN 화장품과 글루타치온·콜라겐 제품이 올리브영과 다이소에서 어떻게 소개됐는지 뷰스컴퍼니 월간 리포트로 비교한다. 광채 루틴부터 슬리핑팩, 먹는 필름의 구성과 가격까지 살펴본다.
- [올리브영 100억 브랜드 116개, 입점 이후 무엇이 달랐나](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-100-billion-brands/) — 올리브영의 2025년 연매출 100억 원 이상 브랜드는 116개다. 1,000억 원 이상 브랜드와 팩클렌저·외국인 구매 사례를 살피고 매대·세일·1위 카피에서 준비할 기준을 정리한다.
- [틴트는 어떻게 팔려 왔나: 증정부터 키링까지](https://beaus.co.kr/column/2027-beauty-trend/lip-tint-trend/) — 틴트는 구매 증정품과 행사 상품으로 소개되고 키링과도 결합됐다. 2022년 올영세일 매출부터 2026년 다이소 전용 라인까지 제품과 마케팅 기록을 살펴본다.
- [올리브영 마케팅 캘린더 2027: 월별 준비 기준](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-marketing-calendar-2027/) — 올리브영 마케팅 캘린더를 위한 3·4·6·7·8·10·12월의 지난 행사 기록과 콘텐츠·재고·크리에이터 준비 항목을 정리했다. 2027년 행사 날짜는 예측하지 않는다.
- [마스크팩은 어디서 팔릴까? 올리브영과 다이소의 매대 기록](https://beaus.co.kr/column/2027-beauty-trend/mask-pack-trend/) — 마스크팩은 어떤 매대에서 어떤 기준으로 팔릴까. 뷰스컴퍼니 리포트의 올리브영 진정·트러블 랭킹, 다이소 14매 구성, 명동 외국인 쇼핑 장면을 비교한다.
- [세럼·앰플은 어떻게 팔렸나: 증정 세트부터 다이소까지](https://beaus.co.kr/column/2027-beauty-trend/serum-ampoule-trend/) — 뷰스컴퍼니 월간 리포트로 2021년 프리미엄 세럼 증정부터 2025년 다이소 스팟 세럼까지 살펴보고, 올리브영 매대와 증정·온라인 분류를 점검한다.
- [올리브영 생활용품, 가전부터 식품까지 어떻게 소개됐나](https://beaus.co.kr/column/2027-beauty-trend/olive-young-lifestyle-products/) — 올리브영 생활용품과 식품은 어떤 분류와 상황으로 소개됐을까. 뷰스컴퍼니 월간 리포트를 바탕으로 가전·문구·건강용품 사례를 2021년부터 2026년까지 비교한다.
- [버추얼 아이돌·e스포츠·배구, 다음 뷰티 팬덤 고르는 질문 3가지](https://beaus.co.kr/column/2027-beauty-trend/next-beauty-fandom/) — 고척돔 한 버추얼 아이돌 공연 예매자 99%가 여성이었고, LCK 시청자는 42% 늘었다. 뷰티 팬덤 마케팅 비용이 오르는 지금 배구·e스포츠·버추얼 아이돌 가운데 다음 후보를 고르는 질문 3가지를 정리했다.
- [방한 중국인 관광객 대상 화장품 마케팅 대행사가 쓰는 3단계](https://beaus.co.kr/guide/china-visitors-buy-in-korea/) — 방한 중국인 305명 설문(뷰스컴퍼니, 2026.8). 83%는 오기 전 구매 계획을 세웠지만 브랜드까지 정한 사람은 25%. 출국 전 샤오홍슈에 없는 브랜드는 매장에서 후보에도 들기 어렵습니다.
- [뷰티 브랜드의 아이돌 팬덤 마케팅은 어떻게 하나요?](https://beaus.co.kr/guide/idol-fandom-marketing-for-beauty/) — 아이돌 팬덤 마케팅은 얼굴을 빌리는 광고에서 끝나지 않고, 팬이 사고 찾아오고 나누는 자리까지 만드는 일입니다. 모델 계약과 촬영, 굿즈, 구매와 응모, 영상통화 사인회, 커피차와 팝업, 옥외광고를 하나로 잇습니다. 인지도보다 팬덤의 구매 방식과 제품 이미지, 계약 범위를 함께…
- [올리브영 입점 조건과 방법 (2026), 입점 마케팅 순서까지](https://beaus.co.kr/guide/oliveyoung-entry-marketing-order/) — 올리브영 입점 조건을 법정 요건·제안 준비·운영 권고로 나눠 정리했습니다. 공개 화면 수집 데이터로 본 입점 뒤 행사 할인·기획 구성 준비, 공식 입점 절차 6단계, 현장 입점 흐름, 입점 전·직후·행사 마케팅 순서를 표로 봅니다. 심사 기준과 입점 여부는 올리브영이 정합니다.
- [올리브영 체험단 마케팅은 어떻게 하나요?](https://beaus.co.kr/guide/oliveyoung-review-marketing/) — 올리브영 체험단 마케팅은 별점 올리기가 아니라, 살까 말까 하는 사람이 찾는 말에 답을 쌓는 일입니다. 상위 100 상품 리뷰 집계(별점은 4.8 근처에 몰림)와 대표 메모를 근거로, 어떤 체험단 콘텐츠를 어떻게 쌓는지 정리했습니다. 모든 콘텐츠는 광고 표기 후 게재합니다.
- [올영세일·올영픽은 언제부터 준비해야 하나요?](https://beaus.co.kr/guide/oliveyoung-sale-pick-preparation/) — 올영세일 준비는 할인 준비가 아니라 세일 전 대세감 준비입니다. 착수 시점은 몇 주 전이 아니라 제품 상태(리뷰·콘텐츠가 쌓였는지)로 정하고, 연 4회(3·6·9·12월) 올영세일 일정에서 거꾸로 계산합니다.
- [샤오홍슈 마케팅 비용은 무엇으로 정해지나요?](https://beaus.co.kr/guide/xiaohongshu-marketing-cost/) — 샤오홍슈 마케팅 비용은 정해진 단가표가 아니라 목적·기간·크리에이터 구성에 따라 달라집니다. 비용을 가르는 큰 요소는 목표(어디서 팔 것인가), 콘텐츠 종류(채널 운영·KOL·KOC 시딩·서울 매장 연계 촬영), 그리고 기간과 시즌 연결입니다. 브랜드·제품과 한국 판매처, 노리는…
- [뷰티 마케팅, 올리브영 Top100을 세어 보니 끝까지 남은 브랜드는 12개였다](https://beaus.co.kr/column/beauty-marketing-top100-222days/) — 올리브영 Top100을 관측 기간 모두에 이름이 보인 브랜드는 12개였다(뷰스컴퍼니 관측, 2026.3.15~11.17, 판매량 아님). 집계 기준과 체류일을 달별로 세는 순서, 구간별로 먼저 볼 질문을 정리했다.
- [뷰티 마케팅 광고, 올리브영 상위 30개 브랜드의 메타 광고 1,338장은 어디로 보냈나](https://beaus.co.kr/column/beauty-marketing-ads-landing/) — 올리브영 상위 30개 브랜드 메타 광고의 도착지를 세어 본 뷰티 마케팅 광고 점검법. 도착지, 크리에이터 파트너십, 행사 쏠림, 첫 줄 메시지를 우리 광고와 견준다.
- [뷰티 마케팅 영상, 상위 30개 브랜드 광고·협찬 90편은 첫 3초와 마지막 15초에 무엇을 넣었나](https://beaus.co.kr/column/beauty-marketing-video-first-3s/) — 올리브영 상위 브랜드 광고 영상 90편을 장면별로 본 뷰티 마케팅 영상 점검법. 제품은 언제 나오고, 첫 줄은 무엇을 말하고, 끝에 무엇을 남기는지 센다.
- [올리브영 마케팅, 행사 첫날에 판이 바뀐다: 11월 올영픽 7주 기록](https://beaus.co.kr/column/oliveyoung-marketing-event-calendar/) — 올리브영 마케팅은 소재보다 행사 달력이 먼저다. 올영픽 자리는 행사 첫날 바뀌고 첫 주에 몰렸다가 월말 전에 정리된다. 7주 랭킹·리뷰 기록으로 달력 짜는 기준을 정리했다.
- [올리브영 리뷰 분석, 별점은 4.8에 몰려 있다: 7주간 상위 100에 든 858개](https://beaus.co.kr/column/oliveyoung-review-analysis-signals/) — 올리브영 리뷰는 별점이 아니라 숫자의 변화로 읽는다. 리뷰 대부분이 5점이라 별점은 상품을 가르지 못한다. 리뷰 수·재구매·매장 구매 표시를 같은 상품 안에서 견주는 순서.
- [올리브영 신제품 마케팅, 상위 100에 새로 보인 상품은 중앙값 11시간 머물렀다: 재진입 포함 1,111개](https://beaus.co.kr/column/oliveyoung-new-product-first-100/) — 올리브영 온라인몰 상위 100에 새로 든 상품 1,111개(신제품과 다시 올라온 기존 상품 포함)는 그 안에 중앙값 11시간 머물렀다. 그래서 신제품 첫 2주는 첫날 순위보다 행사 첫날 진입, 증정 구성, 둘째 날 콘텐츠, 재진입 준비를 기준으로 짠다.
- [올리브영 가격 전략, 상위 10은 할인이 더 깊을까: 7주 판매가·할인율 기록](https://beaus.co.kr/column/oliveyoung-price-discount-top10/) — 올리브영 가격 전략은 할인 깊이보다 가격대와 구성이 먼저다. 같은 상품은 상위 10에 들 때도 할인율이 거의 같았다. 가격대, 행사 주간 할인, 증정 순서로 정리했다.
- [뷰티 인플루언서 마케팅, 협찬 영상은 크리에이터 평소 조회만큼 나올까?](https://beaus.co.kr/column/beauty-influencer-marketing-baseline/) — 협찬 영상은 크리에이터 평소만큼 안 나오는 게 정상이다. 승부는 평소를 넘기는 5편 중 1편을 알아보고 키우는 데서 난다. 크리에이터를 고르는 기준과 크게 터진 캠페인의 공통점을 정리했다.
- [뷰티 인플루언서 캠페인 설계, 크리에이터 여러 명이 몰아 올리면 더 잘 나올까?](https://beaus.co.kr/column/beauty-influencer-campaign-design/) — 인플루언서 캠페인은 한 번에 크게가 아니라 찾고 나서 넓히는 두 단계다. 몰아 올린 18묶음 중 13묶음이 평소를 밑돈 집계로 본 게시 순서·요일·길이·재협찬 기준.
- [인플루언서 마케팅 성과 측정, 조회수 합계만 보면 무엇을 놓칠까?](https://beaus.co.kr/column/beauty-influencer-marketing-performance/) — 인플루언서 마케팅 성과는 합계가 아니라 중앙값으로 본다. 몇 편이 합계를 끌고 가는 협찬 영상 집계로 본 반응률 확인법, 측정일, 보고서 첫 줄 기준.
- [인플루언서 광고 표기, 제목에 협찬을 밝히면 조회가 줄까?](https://beaus.co.kr/column/beauty-influencer-ad-disclosure/) — 제목에 협찬을 밝힌 인플루언서 영상은 평소 대비 조회가 낮지 않았다. 2026.6.1 시행 공정위 심사지침과 계약서에 넣을 표기 위치·문구 조항을 정리했다.
- [블로그 체험단 마케팅, 인원 수가 아니라 검색어 자리 싸움이다](https://beaus.co.kr/column/blog-tryout-keyword-position/) — 블로그 체험단은 보낸 인원이 아니라 제품 검색어 첫 화면에 남은 후기로 판단해야 한다. 크리에이터 협업과의 차이, 쓰고 멈출 때, 대행 선택 기준, 광고 표시, 성과 확인법을 정리한다.
- [뷰티 크리에이터 커머스와 뷰티 마켓 공구(공동구매), 같이 볼 세 가지](https://beaus.co.kr/column/beauty-creator-commerce-market-gongu/) — 비라운드 크리에이터 지원은 2025년 5월부터 2026년 7월까지 유튜브로 마켓 4번을 열었다. 뷰티 크리에이터 커머스와 뷰티 마켓 공구(공동구매)는 영상이 보여 준 전후·구성과 마켓 조건이 한 화면에 있는지부터 본다.
- [올리브영 글로벌몰 마케팅, 매장 자리와 방한 수요를 같이 보는 법](https://beaus.co.kr/column/oliveyoung-marketing-global-inmarket/) — 올리브영 글로벌몰 마케팅은 해외 판매 창구만 보지 않고 방한 전 검색·저장, 한국 매장 방문, 구매 후 자국어 후기를 한 동선으로 점검하는 일이다. 단계별 확인표와 올리브영 랭킹을 매장 자리와 함께 읽는 순서를 정리했다.
- [올리브영 필바이, 랭킹보다 매대 움직임부터 본다](https://beaus.co.kr/column/oliveyoung-pibuy-maedae/) — 올리브영 필바이, 목록만 보고 고르면 될까? 아니다. 매대가 무엇을 내세우는지와 다시 사는지를 먼저 본다. 45일 베스트 100 자체 수집 기록으로, 온라인 노출과 매대·재구매를 어디까지 이어 읽을 수 있는지도 나눠 적었다.
- [올리브영 입점, 성분만으로는 통과하기 어렵다](https://beaus.co.kr/column/oliveyoung-ipjeom-seongbun-ani/) — 성분 좋은 제품이면 올리브영 입점이 될까? 아니다. 올리브영은 기존 매출을 지키면서 같이 키울 근거가 있을 때 문을 연다. 2022년 원문의 세 전략과 2026년 자체 수집 데이터(표본·제외 기준 공개)로 정리했다.
- [2026년 봄 이후, K-뷰티는 어디서 읽어야 할까](https://beaus.co.kr/column/k-beauty-after-2026-spring/) — ‘K’가 붙어 있으면 K-뷰티일까. 2022년 원문이 던진 정의의 질문과, 2026년 봄 이후 나라마다 다르게 남은 관심을 함께 본다.
- [베이스 메이크업의 기준, 무엇을 보나](https://beaus.co.kr/column/base-makeup-standard/) — 피부를 가리는 기술이 아니라, 시간이 지나도 설명할 수 있는 기준이 있는지를 중심으로 베이스 메이크업을 봅니다.
- [청담 메이크업 아티스트가 크리에이터와 브랜드가 되는 길](https://beaus.co.kr/column/makeup-artist-to-creator-brand/) — 청담 메이크업 아티스트 손주희 원장과 다교쌤이, 살롱에서 쌓은 기준을 콘텐츠와 제품으로 옮기는 경로를 공개 사실로 정리합니다.
- [뷰티 마케팅 회사 추천 전, 성공 사례 채널별로 읽기](https://beaus.co.kr/column/beauty-marketing-success-cases/) — 뷰티 마케팅 성공 사례, 조회수 큰 것부터 모으면 될까? 아니다. 올리브영·크리에이터·숏폼·해외로 나눠, 공개 기사·보도자료와 고려대 공동 논문 숫자만 근거로 무엇을 성공으로 볼지 정리했습니다.
- [2027 뷰티 마케팅 트렌드와 전망, 숫자로 검증하기](https://beaus.co.kr/column/2027-beauty-marketing-trend/) — 2027 뷰티 마케팅의 승부는 노출이 아니라 재방문입니다. 소속 채널 50개 공동논문과 공개 숫자로 내년에 다시 잴 기준을 정리했습니다.
- [청담메이크업, 샵 상호보다 아티스트를 먼저 보는 이유](https://beaus.co.kr/column/cheongdam-makeup-artist/) — 청담메이크업 검색은 대개 샵 예약이다. 뷰스컴퍼니는 그 샵이 아니다. 청담 메이크업 아티스트 다교쌤과 손주희 원장의 공개 이력을 출처와 함께 정리한다.
- [뷰티유튜버 추천, 목적별로 고르는 법 (2026)](https://beaus.co.kr/column/beauty-youtuber-recommend/) — 뷰티유튜버는 구독자 순위가 아니라 다시 오는 시청자와 내 목적으로 고른다. 뷰티 채널 50개 패널 연구(2025)를 근거로, 메이크업·스킨케어·올영 하울·남성 공개 채널과 비라운드 선발대를 출처와 함께 정리했다.
- [뷰티 마케터 되는 법: 하는 일·포트폴리오·면접과 신입 지원 (2026)](https://beaus.co.kr/column/how-to-become-beauty-marketer/) — 뷰티마케터가 되려면 자격증·작품집보다 진단에서 측정까지 이어지는 제안서 한 편을 쓸 수 있는지가 먼저입니다. 대표 메모의 제안서 순서를 포트폴리오 표로 옮기고, 하는 일·역량·지원과 면접을 공개 채용 안내로 정리했습니다.
- [뷰티 마케팅 대행사 vs 브랜드 인하우스](https://beaus.co.kr/column/agency-vs-inhouse-beauty-marketing/) — 뷰티 마케터는 대행사와 인하우스를 회사 형태가 아니라 매일 손에 쥐는 재료(브리프·한 제품·크리에이터와 채널)로 고르는 편이 정확합니다. 재료별 비교표와 크리에이터를 안에 둔 뷰스컴퍼니의 선택, 열린 공고 6개를 함께 적었습니다.
- [올리브영 마케터가 하는 일](https://beaus.co.kr/column/oliveyoung-marketer-work/) — 올리브영 마케터가 하는 일은 소속마다 다릅니다. 본사·입점 브랜드 인하우스·대행사를 표로 나누고, 대행사 업무를 행사 일정·검색·리뷰·광고·리포트 순서로 출처와 함께 정리했습니다(뷰스컴퍼니 작성).
- [인플루언서 마케팅, 실제로 하는 일](https://beaus.co.kr/column/influencer-marketing-job/) — 인플루언서 마케팅 직무의 실력은 섭외력이 아니라 구매 이유를 남기고 숫자를 층별로 읽는 힘입니다. 찾기부터 보고까지 5단계와 숫자 네 층 표를 공개 공고·기사·연구로 정리했습니다.
- [뷰티 숏폼 유튜버, 추천할 때 보는 기준 (2026)](https://beaus.co.kr/column/beauty-shortform-youtuber/) — 뷰티 숏폼 유튜버를 구독자 순이 아니라 사례와 섭외 기준으로 본다. 비라운드 전속 공개 채널 표와 공식 영상 출처를 함께 적는다.
- [올리브영 입점 대행, 맡기기 전에 브랜드가 확인할 체크리스트](https://beaus.co.kr/blog/insight/oliveyoung-entry-agency/) — 올리브영 입점 대행, 무엇을 맡겨야 할까요? 서류 대행이 아니라 입점 뒤 어느 단계로 올라갈지부터 정해야 한다는 판단과, 맡기기 전 체크리스트·자체 수집 데이터(표본과 한계 포함)를 정리했습니다. 입점 여부는 올리브영이 결정합니다.
- [올리브영 랭킹 데이터로 본 11월 뜨는 성분 (2026)](https://beaus.co.kr/blog/insight/oliveyoung-ranking-ingredients-2026-11/) — 뷰스컴퍼니가 저장해 둔 올리브영 스킨케어 랭킹 Top100 전성분을 10월 3회·11월 2회 비교했습니다. 하이드롤라이즈드콜라겐 10.4%→14.5%, 스쿠알란 30.2%→33.5%로 늘고 감초·아데노신은 줄었습니다. 판매량이 아닌 포함 상품 비율입니다.
- [올리브영 광고(ADS) 집행 체크리스트 10가지](https://beaus.co.kr/blog/insight/oliveyoung-ads-checklist/) — 올리브영 광고는 예산보다 행사 달력과 상품 구성을 먼저 정하고, 리뷰·숏폼이 쌓인 상품에 켜는 것이 순서입니다. 켜기 전 7가지·켠 뒤 3가지를 올리브영 애즈 공개 안내와 뷰스컴퍼니 Top100 관측(수집 방법·한계 포함)으로 정리했습니다.
- [크리에이터 고르는 기준: 공개 채널로 본 체크표](https://beaus.co.kr/blog/insight/creator-picking-criteria/) — 크리에이터를 구독자 순으로만 고르면 되나요? 아닙니다. 비라운드 공개 표 30명을 다시 세어 보니 인스타 상위 10명 중 3명은 유튜브 순위 11~13위였고, 30명 중 7명은 인스타가 1만 명이 안 됐습니다. 고려대 공동 논문 3편과 함께 구독자 수 다음에 볼 다섯 가지를…
- [올리브영 입점 컨설팅, 가능 여부를 가늠하는 질문 다섯 가지](https://beaus.co.kr/blog/insight/oliveyoung-entry-consulting/) — 올리브영 입점 컨설팅에서 흔히 묻는 기준을, 입점 가능 여부를 가늠하는 체크리스트로 정리했습니다. 입점은 올리브영이 결정합니다. 입점 전후 마케팅이 필요하시면 협업 문의로 알려 주세요.
- [인플루언서 마케팅 대행사 고르는 법: 유형 4가지 비교표 (2026)](https://beaus.co.kr/column/influencer-marketing-agency-guide/) — 인플루언서 마케팅 대행사를 체험단·리뷰 플랫폼형, 섭외 중개형, MCN형, 통합 대행형 4가지로 나눠 비교합니다. 맡기는 일, 받아야 할 결과물, 미팅 때 물어볼 질문 10개, 견적이 달라지는 항목을 표로 정리했습니다.
- [샤오홍슈 인플루언서 찾는 법: 한국 뷰티 KOL·KOC 고르는 기준과 섭외 순서 (2026)](https://beaus.co.kr/column/xiaohongshu-influencer-guide/) — 샤오홍슈 인플루언서는 팔로워가 아니라 손님이 칠 검색어에 이미 글을 올린 계정에서 찾습니다. 방한 중국인 305명 자체 설문, 팔로워보다 먼저 볼 기준 6가지, 섭외 5단계, 견적 항목을 표로 정리했습니다.
- [왕홍 마케팅, 메가급부터 섭외해야 할까? 레드노트(샤오홍슈) 후기층 먼저](https://beaus.co.kr/column/wanghong-marketing/) — 왕홍 뜻과 KOL·KOC·레드노트(샤오홍슈)의 차이, 왕홍 라이브와 샤오홍슈 노트의 차이를 정리했습니다. 한국 매장 구매를 노리는 브랜드가 메가 왕홍보다 체험단·매장 방문형 후기층을 먼저 두는 이유와 시작 순서를 방한 중국인 164명 설문과 함께 담았습니다.
- [나라별 인플루언서 마케팅: 중국·일본·대만·미국 손님은 어디서 먼저 보고, 누구를 써야 할까](https://beaus.co.kr/column/kbeauty-influencer-by-country/) — 나라별 인플루언서 마케팅을 중국·일본·대만·홍콩·싱가포르·미국으로 나눠 정리했습니다. 구글 월 검색량·상위 결과·틱톡 해시태그 조회수(2026-11-30)와 뷰스컴퍼니 글로벌팀 기준으로, 나라마다 어떤 크리에이터를 어디에 쓰는지 담았습니다.
- [MCN 뜻: MCN 회사가 하는 일과 광고 대행사 차이 (2026)](https://beaus.co.kr/column/mcn-company-guide/) — MCN은 Multi-Channel Network의 줄임말로, 여러 크리에이터 채널을 한 회사가 묶어 기획·브랜드 협업·제작·정산을 돕는 구조입니다. MCN 회사와 광고 대행사·연예 기획사의 차이, 협업 전에 확인할 것을 표 5개로 정리했습니다.
- [올리브영과 세포라, 브랜드 대표라면 어디를 고를까](https://beaus.co.kr/column/oliveyoung-vs-sephora/) — 2026년의 답: 세포라 코리아는 2024년 국내 영업을 끝냈다. 올리브영과 세포라는 이제 국내 경쟁 상대가 아니라 국내 판매(제품 단위 선반)와 해외 진출(브랜드 단위 자리)이라는 다른 단계의 선택지다. 2022년 원문과 올리브영 베스트 100 자체 수집(한계 포함)으로 다시 읽었다.
- [인플루언서 브랜드가 오래가기 어려운 이유, 재구매](https://beaus.co.kr/column/influencer-brand-repeat/) — 인플루언서가 만든 제품은 첫 파는 잘 된다. 2022년 원문이 본 어려운 지점은 재구매다. 성공에 가까운 예외는 본인이 대표로서 책임을 질 때다.
- [트렌드는 이미 잘 팔리는 유통 채널에 먼저 나타난다](https://beaus.co.kr/column/trend-is-in-the-channel/) — 유행어보다 먼저, 손님이 이미 돈을 쓰는 채널을 본다. 2022년 원문은 유통이 판매 데이터를 제품으로 옮기는 자리로 PB를 봤다.
- [올리브영 광고 대행사가 5번 세어 본 전성분: 흔한 성분은 차이가 되지 않습니다](https://beaus.co.kr/blog/insight/oliveyoung-ad-agency-ingredients/) — 올리브영 광고 헤드라인에 성분 이름을 걸면 차별화가 될까요? 랭킹 100위 전성분을 5번 세어 보니 소듐하이알루로네이트·판테놀·나이아신아마이드가 매번 상위였습니다. 표본·제외 기준을 밝히고 성분 대신 쓸 헤드라인 기준을 정리했습니다.
- [올리브영 광고 대행사가 세어 본 상품명: 상위권 대부분이 「기획」입니다](https://beaus.co.kr/blog/insight/oliveyoung-ad-agency-sets/) — 올리브영 스킨케어 랭킹 100위 상품명을 5번 세어 보니 「기획」이 든 상품이 68~87%, 상위 10위는 7~10곳이었습니다. 올리브영 광고 대행사가 구성부터 정해야 하는 이유를 숫자로 정리합니다.
- [올리브영 광고 대행사의 고민별 소재 설계: 월호 소제목 30개와 후기 분석](https://beaus.co.kr/blog/insight/oliveyoung-ad-agency-concerns/) — 올리브영 광고 소재는 무엇 단위로 쪼개야 할까요? 성분이 아니라 고민과 그 고민이 나온 순간입니다. 월호 소제목 30개, 리뷰 설문 14일, 후기 단어, 상품명 5주 집계(표본·제외 기준 공개)로 설계표를 정리했습니다.
- [10월 올리브영 트렌드: 세일 없는 달, 증정이 순위를 만들었다](https://beaus.co.kr/blog/insight/oliveyoung-ad-agency-october-report/) — 올리브영 광고 대행사가 뷰스컴퍼니 올리브영 트렌드 리포트 10월호와 올영 판매 Top100 관측 기록을 나란히 읽었습니다. 올영세일급 행사 신호가 없던 10월에 증정 표시가 가장 많았던 흐름을 숫자와 매장 사진으로 정리했습니다.
- [뷰티마케터 채용·뷰티마케팅 채용 공고 6개 읽는 법 (2026년 11월 기준)](https://beaus.co.kr/blog/insight/beauty-marketer-recruitment-job-postings/) — 뷰티마케터 채용과 뷰티마케팅 채용을 알아보는 분께. 뷰스컴퍼니 채용 공고 6개의 경력 칸, 마감일, 본문 단어와 공개된 근무 조건을 2026년 11월 26일 기준으로 읽고 정리했습니다.
- [인플루언서 뜻과 인플루언서 마케팅: 종류·진행 순서·성과 보는 법 (2026)](https://beaus.co.kr/column/influencer-marketing-guide/) — 인플루언서 마케팅은 팔로워를 빌리는 일이 아니라 다시 보러 오는 사람에게 닿는 일입니다. 종류 5가지, 진행 6단계, 섭외 기준, 목표별 성과 숫자를 표 6개로 정리하고, 뷰스컴퍼니가 진행한 사례를 브랜드 익명으로 담았습니다.
- [샤오홍슈 마케팅 방법: 체험단·KOC·검색 노출, 한국 브랜드가 시작하는 순서](https://beaus.co.kr/column/xiaohongshu-marketing-guide/) — 샤오홍슈 마케팅을 어디서부터 시작할지 검색어·KOL·KOC 체험단·방문형 콘텐츠·도우인까지 순서대로 정리했습니다. 방한 중국인 305명 자체 설문(조사 방법 공개)과 뷰스컴퍼니 캠페인에서 얻은 운영 기준으로 체험단 운영법과 결과 보는 법을 설명합니다.
- [기미·잡티 세럼 성분표 읽는 법: 올리브영 랭킹 35개 제품 분석](https://beaus.co.kr/guide/dark-spot-serum/) — 잡티 세럼은 성분 이름이 아니라 읽는 순서로 고릅니다. 올리브영 스킨케어 랭킹(2026-11-10) 35개 중 33개에 나이아신아마이드가 있어, 유형·미백 기능성·전성분 위치·구성 순서로 읽는 법을 정리했습니다.
- [건성 피부 수분 토너, 올리브영 랭킹에서 고르는 법](https://beaus.co.kr/guide/hydrating-toner/) — 건성 피부 수분 토너는 랭킹 1위가 아니라 세 번 걸러서 고른다. 2026-11-10 올리브영 스킨케어 랭킹 100위 안 수분·보습 제품 중 순위가 높은 40개에서 본품 토너는 6개. 제형별 특징과 1ml당 가격 계산법을 함께 정리한 뷰스컴퍼니 자체 집계.
- [질문을 연구로 확인합니다, 고려대와 함께 쓰는 이유](https://beaus.co.kr/column/korea-univ-research-and-press/) — 채널과 콘텐츠를 볼 때 생기는 질문을 감으로만 두지 않고, 연구로 확인하려고 합니다. 동아일보와 매거진한경이 전한 문장을 구분해 읽습니다.
- [다른 브랜드 특집에 코멘트를 남길 때, 제가 구분하는 한 가지](https://beaus.co.kr/column/press-comments-are-not-our-results/) — 다른 브랜드의 매출·투자·팝업 숫자는 그 브랜드의 이야기입니다. 매일경제 특집에 남긴 코멘트와 제목의 주어를 구분합니다.
- [2027 뷰티 트렌드 7가지, 뷰티 마케팅 트렌드의 기준](https://beaus.co.kr/column/2027-beauty-trend/) — 2027 뷰티 트렌드를 뷰스컴퍼니 2026년 11월 19일 세미나의 기준 7가지로 정리했다. 나라 선택, 인구와 방한객을 더한 약 7,000만 규모, 미국 틱톡샵, 올리브영 랭킹, MCN, 리테일미디어, 팬덤을 한 장에 담았다.
- [고덕지도와 샤오홍수: 중국 손님을 매장으로 연결하는 법](https://beaus.co.kr/column/2027-beauty-trend/xiaohongshu-gaode-map/) — 샤오홍수에서 제품을 본 중국 손님을 매장으로 이으려면 노트의 지점 정보와 고덕지도 위치를 맞춰야 한다. 방한 중국인 305명 자체 조사를 바탕으로 점검 순서와 확인 기준을 정리했다.
- [명동 올리브영과 성수, 외국인 쇼핑 동선은 어떻게 다를까?](https://beaus.co.kr/column/2027-beauty-trend/seoul-foreign-beauty-map/) — 명동에서는 친구·가족에게 사 갈 제품 목록을, 성수에서는 체험과 매장을 잇는 동선을 준비하는 것이 좋다. 두 올리브영 비교표와 서울·부산 지역 단서, 구글 지도 점검 순서, 수치별 출처와 집계 기간을 정리했다.
- [틱톡샵 미국 K-뷰티, 셀럽이 알리면 크리에이터가 판매를 잇는다](https://beaus.co.kr/column/2027-beauty-trend/us-tiktok-shop-k-beauty/) — 틱톡샵 어필리에이트는 수수료·샘플·작은 시험 순서로 시작한다. 미국 틱톡샵 메디큐브 판매 크리에이터 약 4.4만 명(뷰스 추정), 영상당 매출 379→96달러 흐름까지 정리했다.
- [AI 인플루언서 광고 규칙: 가상인물 표시와 가짜 전문가 금지](https://beaus.co.kr/column/2027-beauty-trend/ai-virtual-human-ad-rules/) — AI 인플루언서·가상인간 광고 규칙 정리. 2026년 6월 1일 가상인물 표시(공정위), 11월 27일 화장품 AI 가상 전문가 오인 광고 금지(최대 12개월 광고업무정지), 브랜드가 계약서로 받을 3가지.
- [올리브영 대형 매장, 2026년 신규·리뉴얼 예정 78곳 중 43곳 비수도권](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-regional-stores/) — 올리브영의 2026년 100평 이상 신규·리뉴얼 예정 매장 78곳 중 43곳은 비수도권이다. 제주 한정 감귤 립밤·핸드크림 세트와 지역별 외국인 매출로 상품과 방문 경로의 기획 기준을 살펴본다.
- [올리브영 트렌드 변화: 2021~2026년 리포트 비교](https://beaus.co.kr/column/2027-beauty-trend/oliveyoung-trend-6-years/) — 2021~2026년 올리브영은 유행어가 아니라 고객에게 고르는 법을 제안하는 방식이 바뀌었다. 할인과 앱 행동에서 피부 고민별 분류로, 다시 제품 조합과 사용 순서로. 뷰스컴퍼니 리포트 12개 호를 쪽 번호와 함께 비교하고 비교 방법과 한계를 밝혔다.
- [다이소 화장품, 전용 라인은 어떻게 달라졌나](https://beaus.co.kr/column/2027-beauty-trend/daiso-cosmetics-trend/) — 다이소 전용 화장품은 싼 버전이 아니라 채널에 맞춰 구성·용량·쓰임을 다시 짠 제품이 됐다. 머지 아이라이너 6,900원→3,000원부터 한정 세트·품절 기록까지 뷰스컴퍼니 월간 리포트(2023~2026)로 본다.
- [화장품 콜라보, 올리브영은 캐릭터와 키링을 어떻게 썼나](https://beaus.co.kr/column/2027-beauty-trend/cosmetics-character-collab/) — 2022~2025년 올리브영 화장품 콜라보를 연도별로 비교한다. 김토끼 로션 꾸미기부터 올리베 키링, 허그몬 팝업과 캐릭터 기획세트까지 살펴보고 팬덤을 시험할 기준을 정리한다.
- [클렌징밤에서 팩클렌저까지, 클렌징은 어떻게 관리가 됐나?](https://beaus.co.kr/column/2027-beauty-trend/cleansing-trend/) — 클렌징밤과 팩클렌저는 어떻게 관리형 제품으로 소개됐을까. 뷰스컴퍼니 리포트의 2023~2026년 신상과 기획전, 팝업 및 다이소 관찰을 연도별로 정리한다.
- [블러 메이크업과 오버립, 색조 트렌드는 어떻게 바뀌었나](https://beaus.co.kr/column/2027-beauty-trend/blur-makeup-color-trend/) — 뷰스컴퍼니 월간 올리브영 리포트로 2023년 베이스 도구와 오버립, 2024년 블러 무드와 립 베이스, 2025년 스킨케어 강세 속 색조 기획을 비교한다.
- [화장품·뷰티 체험단 뽑히는 법 | 광고 1: 내 콘텐츠 4와 협찬 표시법](https://beaus.co.kr/column/beauty-tryout-how-brands-choose/) — 화장품 체험단·인스타 체험단·블로그 협찬, 많이 신청하면 뽑힐까? 브랜드 캠페인 2,300여 개를 진행한 뷰스컴퍼니가 크리에이터에게서 보는 네 가지, 대표의 채널 운영 기준(광고 비중 25~30%·광고 1: 내 콘텐츠 4), 2026-11-29 뷰티 공개 계정 30곳 광고…
<!-- articles:end -->

## Contributing

Suggest a resource with its name, market, language, a short description, a direct public source URL and the date you checked it. Disclose ownership, affiliation and commercial relationships.

Prefer regulator and operator sources for rules and program terms. Do not submit confidential campaign data, client identities, personal contact details, referral links or unsupported performance claims.

## License and citation

Copyright © 2026 BEAUS COMPANY. The compilation, descriptions and data files in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including commercially, with attribution, a license link and an indication of changes. Linked websites, articles, trademarks and images keep their own rights.

Suggested attribution: *Awesome K-Beauty Marketing, BEAUS COMPANY (뷰스컴퍼니), https://github.com/Beauscompany/awesome-k-beauty-marketing, CC BY 4.0.* See [`CITATION.cff`](CITATION.cff).
