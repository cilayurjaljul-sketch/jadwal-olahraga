# Kode Penting - Aplikasi Jadwal Olahraga (GerakYuk)

Kode lengkap ada di `www/index.html`. Berikut bagian intinya.

## 1. Struktur data
```js
DB = {
  users:    [{id, nama, email, pass, berat, target}],          // target = sesi per minggu
  sessions: [{id, userId, jenis, hari:[0..6], jam, durasi, catatan}],  // 0 = Senin
  done:     { [userId]: ['idSesi|2026-12-07', ...] }           // sesi yang sudah selesai per tanggal
}
```
Sesi disimpan satu kali tetapi berulang tiap minggu pada hari yang dipilih. Status selesai dicatat per tanggal, jadi progres tiap minggu terpisah.

## 2. Menghitung sesi pada satu minggu
```js
const dayIdx = d => (d.getDay() + 6) % 7;                 // Senin = 0
const weekStart = off => addDays(today(), -dayIdx(today()) + off * 7);

function occ(off) {
  const ws = weekStart(off), out = [];
  for (let i = 0; i < 7; i++)
    mySessions().filter(s => s.hari.includes(i))
      .forEach(s => out.push({s, date: dk(addDays(ws, i)), idx: i}));
  return out;
}
```

## 3. Tandai selesai
```js
function toggleDone(id, date) {
  if (date > dk(today())) return toast('Sesi ini belum waktunya');   // tidak boleh untuk hari depan
  const set = doneSet(), k = id + '|' + date, i = set.indexOf(k);
  i >= 0 ? set.splice(i, 1) : set.push(k);
  save(); render();
}
```

## 4. Progres mingguan, kalori, dan streak
```js
const all  = occ(0);
const done = all.filter(o => isDone(o.s.id, o.date));
const pct  = all.length ? done.length / all.length : 0;      // lingkaran progres

// kalori ≈ MET × berat badan (kg) × durasi (jam)
const kalori = s => Math.round(jenis(s.jenis).met * S.user.berat * s.durasi / 60);

function streak() {          // hari berturut-turut yang ada sesi selesai
  let n = 0, d = today();
  for (let i = 0; i < 365; i++, d = addDays(d, -1)) {
    const has = doneSet().some(x => x.split('|')[1] === dk(d));
    if (has) n++; else if (i > 0) break;
  }
  return n;
}
```

## 5. Validasi form sesi
```js
if (!f.hari.length)                         e.hari   = 'Pilih minimal satu hari';
if (!f.jam)                                 e.jam    = 'Jam mulai wajib diisi';
if (!(+f.durasi >= 5 && +f.durasi <= 240))  e.durasi = 'Durasi 5-240 menit';
// cegah dua sesi di jam dan hari yang sama
const bentrok = mySessions().find(s => s.id !== S.params.id && s.jam === f.jam
                                    && s.hari.some(h => f.hari.includes(h)));
if (bentrok) e.jam = `Sudah ada ${bentrok.jenis} di jam ini pada hari yang sama`;
```
