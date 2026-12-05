# CATTE ONLINE (Prototype)

កម្មវិធី Web/PWA សម្រាប់បៀរ CATTE ៤ នាក់ ម្នាក់ ៦ សន្លឹក។ អាចបើកលើ Android/iPhone តាម browser ហើយ Add to Home Screen។

## 1) រៀបចំ Supabase
1. បង្កើត project ថ្មីនៅ https://supabase.com
2. ចូល SQL Editor → New query → paste `supabase/schema.sql` → Run។
3. ចូល Project Settings → API។ ចម្លង Project URL និង `anon` public key។
4. បញ្ចូលក្នុង `config.js` ជំនួស `YOUR-PROJECT` និង `YOUR_SUPABASE_ANON_PUBLIC_KEY`។
5. Authentication → Providers → Email បើក Email provider។ សម្រាប់សាកល្បង អាចបិទ Confirm email ក្នុង Auth settings ប៉ុន្តែមុនដាក់ប្រើពិតគួរបើកវិញ។

## 2) ដាក់លើ GitHub Pages
1. បង្កើត GitHub repository ថ្មី។
2. Upload ឯកសារទាំងអស់ក្នុង folder នេះ (រក្សា `supabase/schema.sql` នៅទីតាំងដដែល)។
3. Settings → Pages → Deploy from branch → `main` / root។
4. បើក URL ដែល GitHub Pages ផ្តល់ឱ្យ។

## 3) របៀបលេង
- អ្នកលេង ៤ នាក់ចូលបន្ទប់ដោយលេខកូដ។
- ម្ចាស់បន្ទប់ចុចចាប់ផ្តើម។
- ម្នាក់ៗទទួលបៀរ ៦ សន្លឹក។
- លេង ៦ វគ្គ។ អ្នកលេងត្រូវតាមទឹក (suit) ប្រសិនបើមានបៀរទឹកនោះ។
- បៀរធំជាងគេក្នុងទឹកដែលបានបើក ឈ្នះវគ្គ និងទទួល ១ ពិន្ទុ។
- អ្នកមានពិន្ទុច្រើនជាងគេឈ្នះ។

## ចំណាំសំខាន់
នេះជាគំរូ CATTE online ដែលប្រើច្បាប់ trick-taking សាមញ្ញ ដើម្បីឱ្យមានប្រព័ន្ធចែកបៀរ/វេន/ពិន្ទុដំណើរការ។ ច្បាប់ CATTE តាមតំបន់អាចខុសគ្នា (ជាពិសេសច្បាប់កាត់, ឈ្នះវគ្គ និងចុងហ្គេម)។ សូមផ្ទៀងផ្ទាត់ច្បាប់ពិតដែលអ្នកលេងជាមួយគ្នា មុនប្រើជាផ្លូវការ។ មិនមានការភ្នាល់ ឬប្រាក់ពិតទេ។

## សុវត្ថិភាព
- កុំដាក់ `service_role` key នៅក្នុង `config.js` ឬ frontend។
- ប្រើតែ `anon` public key; ការអាន/សរសេរហ្គេមធ្វើតាម SQL RPC ដែលពិនិត្យ auth។
- មុនប្រើប្រាស់ជាសាធារណៈ គួរបន្ថែម rate limiting, report/ban, reconnect flow និងការធ្វើតេស្ត SQL ដោយអ្នកជំនាញ។
