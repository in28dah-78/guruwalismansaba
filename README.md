import React, { useState, useEffect, useMemo, useRef, useCallback } from 'react';

// ============================================================================
// 0. IKON SVG BAWAAN (ZERO EXTERNAL DEPENDENCY AGAR PREVIEW SELALU BERJALAN)
// ============================================================================
const createSvgIcon = (paths) =>
  function SvgIcon({ className = 'w-4 h-4' }) {
    return (
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        strokeWidth="2"
        strokeLinecap="round"
        strokeLinejoin="round"
        className={className}
        aria-hidden="true"
      >
        {paths}
      </svg>
    );
  };

const LayoutDashboard = createSvgIcon(
  <>
    <rect x="3" y="3" width="7" height="9" rx="1" />
    <rect x="14" y="3" width="7" height="5" rx="1" />
    <rect x="14" y="12" width="7" height="9" rx="1" />
    <rect x="3" y="16" width="7" height="5" rx="1" />
  </>
);
const Building2 = createSvgIcon(
  <>
    <path d="M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z" />
    <path d="M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2" />
    <path d="M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2" />
    <path d="M10 6h4" />
    <path d="M10 10h4" />
    <path d="M10 14h4" />
    <path d="M10 18h4" />
  </>
);
const UserCheck = createSvgIcon(
  <>
    <path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
    <circle cx="9" cy="7" r="4" />
    <polyline points="16 11 18 13 22 9" />
  </>
);
const Users = createSvgIcon(
  <>
    <path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
    <circle cx="9" cy="7" r="4" />
    <path d="M22 21v-2a4 4 0 0 0-3-3.87" />
    <path d="M16 3.13a4 4 0 0 1 0 7.75" />
  </>
);
const CalendarDays = createSvgIcon(
  <>
    <rect x="3" y="4" width="18" height="18" rx="2" />
    <line x1="16" y1="2" x2="16" y2="6" />
    <line x1="8" y1="2" x2="8" y2="6" />
    <line x1="3" y1="10" x2="21" y2="10" />
  </>
);
const ClipboardList = createSvgIcon(
  <>
    <rect x="8" y="2" width="8" height="4" rx="1" />
    <path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2" />
    <path d="M12 11h4" />
    <path d="M12 16h4" />
    <path d="M8 11h.01" />
    <path d="M8 16h.01" />
  </>
);
const MessageSquareText = createSvgIcon(
  <>
    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" />
    <path d="M13 8H7" />
    <path d="M17 12H7" />
  </>
);
const History = createSvgIcon(
  <>
    <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8" />
    <path d="M3 3v5h5" />
    <path d="M12 7v5l4 2" />
  </>
);
const BarChart3 = createSvgIcon(
  <>
    <path d="M3 3v18h18" />
    <path d="M18 17V9" />
    <path d="M13 17V5" />
    <path d="M8 17v-3" />
  </>
);
const Paperclip = createSvgIcon(
  <path d="m21.44 11.05-9.19 9.19a6 6 0 0 1-8.49-8.49l8.57-8.57A4 4 0 1 1 18 8.84l-8.59 8.57a2 2 0 0 1-2.83-2.83l8.49-8.48" />
);
const FileText = createSvgIcon(
  <>
    <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z" />
    <polyline points="14 2 14 8 20 8" />
    <line x1="16" y1="13" x2="8" y2="13" />
    <line x1="16" y1="17" x2="8" y2="17" />
  </>
);
const Settings = createSvgIcon(
  <>
    <circle cx="12" cy="12" r="3" />
    <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" />
  </>
);
const Plus = createSvgIcon(
  <>
    <line x1="12" y1="5" x2="12" y2="19" />
    <line x1="5" y1="12" x2="19" y2="12" />
  </>
);
const Edit = createSvgIcon(
  <>
    <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7" />
    <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z" />
  </>
);
const Trash2 = createSvgIcon(
  <>
    <polyline points="3 6 5 6 21 6" />
    <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2" />
  </>
);
const Search = createSvgIcon(
  <>
    <circle cx="11" cy="11" r="8" />
    <line x1="21" y1="21" x2="16.65" y2="16.65" />
  </>
);
const Download = createSvgIcon(
  <>
    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
    <polyline points="7 10 12 15 17 10" />
    <line x1="12" y1="15" x2="12" y2="3" />
  </>
);
const Upload = createSvgIcon(
  <>
    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
    <polyline points="17 8 12 3 7 8" />
    <line x1="12" y1="3" x2="12" y2="15" />
  </>
);
const Printer = createSvgIcon(
  <>
    <polyline points="6 9 6 2 18 2 18 9" />
    <path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2" />
    <rect x="6" y="14" width="12" height="8" />
  </>
);
const Copy = createSvgIcon(
  <>
    <rect x="9" y="9" width="13" height="13" rx="2" />
    <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
  </>
);
const CheckCircle2 = createSvgIcon(
  <>
    <circle cx="12" cy="12" r="10" />
    <path d="m9 12 2 2 4-4" />
  </>
);
const AlertCircle = createSvgIcon(
  <>
    <circle cx="12" cy="12" r="10" />
    <line x1="12" y1="8" x2="12" y2="12" />
    <line x1="12" y1="16" x2="12.01" y2="16" />
  </>
);
const X = createSvgIcon(
  <>
    <line x1="18" y1="6" x2="6" y2="18" />
    <line x1="6" y1="6" x2="18" y2="18" />
  </>
);
const Menu = createSvgIcon(
  <>
    <line x1="3" y1="12" x2="21" y2="12" />
    <line x1="3" y1="6" x2="21" y2="6" />
    <line x1="3" y1="18" x2="21" y2="18" />
  </>
);
const Sparkles = createSvgIcon(
  <path d="m12 3-1.9 5.8a2 2 0 0 1-1.3 1.3L3 12l5.8 1.9a2 2 0 0 1 1.3 1.3L12 21l1.9-5.8a2 2 0 0 1 1.3-1.3L21 12l-5.8-1.9a2 2 0 0 1-1.3-1.3L12 3Z" />
);
const Lock = createSvgIcon(
  <>
    <rect x="3" y="11" width="18" height="11" rx="2" />
    <path d="M7 11V7a5 5 0 0 1 10 0v4" />
  </>
);
const LogOut = createSvgIcon(
  <>
    <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" />
    <polyline points="16 17 21 12 16 7" />
    <line x1="21" y1="12" x2="9" y2="12" />
  </>
);
const Save = createSvgIcon(
  <>
    <path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z" />
    <polyline points="17 21 17 13 7 13 7 21" />
    <polyline points="7 3 7 8 15 8" />
  </>
);
const ImageIcon = createSvgIcon(
  <>
    <rect x="3" y="3" width="18" height="18" rx="2" />
    <circle cx="8.5" cy="8.5" r="1.5" />
    <polyline points="21 15 16 10 5 21" />
  </>
);
const FileSpreadsheet = createSvgIcon(
  <>
    <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z" />
    <polyline points="14 2 14 8 20 8" />
    <path d="M8 13h2" />
    <path d="M8 17h2" />
    <path d="M14 13h2" />
    <path d="M14 17h2" />
  </>
);
const BookOpen = createSvgIcon(
  <>
    <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z" />
    <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z" />
  </>
);
const ShieldCheck = createSvgIcon(
  <>
    <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z" />
    <path d="m9 12 2 2 4-4" />
  </>
);
const RefreshCw = createSvgIcon(
  <>
    <polyline points="23 4 23 10 17 10" />
    <polyline points="1 20 1 14 7 14" />
    <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15" />
  </>
);
const Eye = createSvgIcon(
  <>
    <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z" />
    <circle cx="12" cy="12" r="3" />
  </>
);
const HelpCircle = createSvgIcon(
  <>
    <circle cx="12" cy="12" r="10" />
    <path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3" />
    <line x1="12" y1="17" x2="12.01" y2="17" />
  </>
);
const Check = createSvgIcon(<polyline points="20 6 9 17 4 12" />);
const FileDown = createSvgIcon(
  <>
    <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z" />
    <polyline points="14 2 14 8 20 8" />
    <path d="M12 18v-6" />
    <path d="m9 15 3 3 3-3" />
  </>
);

// ============================================================================
// 1. DATABASE PERMANEN (INDEXEDDB + FALLBACK LOCALSTORAGE)
// ============================================================================
const IDB_NAME = 'GuruWaliSMA_PermanentDB';
const IDB_VERSION = 1;
const IDB_STORE = 'collections';

const openIDB = () =>
  new Promise((resolve) => {
    try {
      if (typeof indexedDB === 'undefined') return resolve(null);
      const req = indexedDB.open(IDB_NAME, IDB_VERSION);
      req.onupgradeneeded = (e) => {
        const database = e.target.result;
        if (!database.objectStoreNames.contains(IDB_STORE)) {
          database.createObjectStore(IDB_STORE);
        }
      };
      req.onsuccess = () => resolve(req.result);
      req.onerror = () => resolve(null);
    } catch {
      resolve(null);
    }
  });

const idbGet = async (key) => {
  try {
    const database = await openIDB();
    if (!database) {
      const raw = localStorage.getItem(`gw_sma_${key}`);
      return raw ? JSON.parse(raw) : null;
    }
    return await new Promise((resolve) => {
      const tx = database.transaction(IDB_STORE, 'readonly');
      const req = tx.objectStore(IDB_STORE).get(key);
      req.onsuccess = () => resolve(req.result ?? null);
      req.onerror = () => resolve(null);
    });
  } catch {
    return null;
  }
};

const idbSet = async (key, value) => {
  try {
    const database = await openIDB();
    if (!database) {
      localStorage.setItem(`gw_sma_${key}`, JSON.stringify(value));
      return true;
    }
    return await new Promise((resolve) => {
      const tx = database.transaction(IDB_STORE, 'readwrite');
      const req = tx.objectStore(IDB_STORE).put(value, key);
      req.onsuccess = () => resolve(true);
      req.onerror = () => resolve(false);
    });
  } catch {
    return false;
  }
};

// ============================================================================
// 2. KONSTANTA, PANDUAN PENGISIAN & STRUKTUR DEFAULT
// ============================================================================
const ASPEK_PEMANTAUAN = [
  {
    key: 'akademik',
    label: 'Akademik',
    panduanDeskripsi:
      'Contoh: Peserta didik menunjukkan peningkatan pemahaman pada mata pelajaran Matematika dan Fisika, namun masih memerlukan penguatan pada keterampilan manajemen waktu belajar mandiri.',
    panduanTindakLanjut:
      'Contoh: Menyusun jadwal belajar terstruktur bersama siswa dan mendorong keaktifan bertanya saat sesi pembelajaran di kelas.',
    panduanKeterangan:
      'Contoh: Nilai asesmen formatif meningkat dibandingkan bulan sebelumnya.',
  },
  {
    key: 'karakter',
    label: 'Karakter',
    panduanDeskripsi:
      'Contoh: Peserta didik menunjukkan sikap sopan santun, jujur, serta mampu menghargai pendapat teman saat berdiskusi kelompok.',
    panduanTindakLanjut:
      'Contoh: Memberikan penguatan positif atas perilaku teladan dan melibatkan siswa sebagai koordinator kegiatan kelas.',
    panduanKeterangan:
      'Contoh: Konsisten menerapkan budaya 5S di lingkungan sekolah.',
  },
  {
    key: 'sosialEmosional',
    label: 'Sosial-Emosional',
    panduanDeskripsi:
      'Contoh: Peserta didik mampu menjalin relasi pertemanan yang sehat, namun terkadang masih merasa cemas ketika diminta melakukan presentasi di depan kelas.',
    panduanTindakLanjut:
      'Contoh: Melatih kepercayaan diri melalui presentasi kelompok kecil dan memberikan umpan balik yang membangun.',
    panduanKeterangan:
      'Contoh: Perlu pendampingan berkelanjutan pada aspek komunikasi publik.',
  },
  {
    key: 'kedisiplinan',
    label: 'Kedisiplinan',
    panduanDeskripsi:
      'Contoh: Kehadiran peserta didik mencapai 95%, mengenakan atribut seragam sesuai tata tertib, dan mengumpulkan tugas tepat waktu.',
    panduanTindakLanjut:
      'Contoh: Memberikan apresiasi atas kedisiplinan yang terjaga serta mengingatkan konsistensi ketepatan waktu hadir pagi.',
    panduanKeterangan:
      'Contoh: Tidak terdapat catatan pelanggaran tata tertib selama periode ini.',
  },
  {
    key: 'potensiMinat',
    label: 'Potensi & Minat',
    panduanDeskripsi:
      'Contoh: Peserta didik memiliki minat tinggi pada bidang karya ilmiah remaja (KIR) dan desain grafis digital.',
    panduanTindakLanjut:
      'Contoh: Merekomendasikan keikutsertaan pada ekstrakurikuler KIR dan menginformasikan peluang lomba tingkat provinsi.',
    panduanKeterangan:
      'Contoh: Berpotensi menjadi perwakilan sekolah dalam ajang OPSI.',
  },
];

const DEFAULT_SCHOOL_IDENTITY = {
  namaSekolah: 'SMA Negeri 1 Bandar Lampung',
  logoBase64: '',
  namaDinas: 'Dinas Pendidikan dan Kebudayaan Provinsi Lampung',
  tahunAjaranAktif: '2026/2027',
  daftarTahunAjaran: ['2024/2025', '2025/2026', '2026/2027', '2027/2028'],
  semesterAktif: 'Ganjil',
  namaKepalaSekolah: '',
  nipKepalaSekolah: '',
  kotaKabupaten: 'Bandar Lampung',
  periodeLaporan: 'Semester Ganjil Tahun Pelajaran 2026/2027',
  activeGuruId: '',
  alamatSekolah: '',
};

const createEmptyPemantauan = () => ({
  akademik: { deskripsi: '', tindakLanjut: '', keterangan: '' },
  karakter: { deskripsi: '', tindakLanjut: '', keterangan: '' },
  sosialEmosional: { deskripsi: '', tindakLanjut: '', keterangan: '' },
  kedisiplinan: { deskripsi: '', tindakLanjut: '', keterangan: '' },
  potensiMinat: { deskripsi: '', tindakLanjut: '', keterangan: '' },
});

const createEmptyTopik = () => ({
  permasalahanKebutuhan: '',
  halPerhatian: '',
  hasilDiskusi: '',
  potensiPerkembangan: '',
  rencanaGuruWali: '',
  rekomendasiSiswa: '',
  koordinasiOrtu: '',
  koordinasiMapelBK: '',
  targetBerikutnya: '',
  ringkasanHasil: '',
  catatanPenting: '',
  rencanaPemantauanSelanjutnya: '',
});

const createEmptyDeskripsiOtomatis = () => ({
  deskripsiPerkembangan: '',
  ringkasanPemantauan: '',
  deskripsiTindakLanjut: '',
  kesimpulanPembinaan: '',
  rekomendasiBerikutnya: '',
});

// ============================================================================
// 3. FUNGSI UTILITAS (KOMPRESI GAMBAR, GENERATOR NARASI, EXCEL/CSV, LAPORAN A4)
// ============================================================================

/**
 * Mengompresi gambar agar hemat ukuran dokumen Firestore (< 1MB)
 */
const compressImageToBase64 = (file, maxWidth = 700, quality = 0.72) => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onerror = () => reject(new Error('Gagal membaca file gambar.'));
    reader.onload = (event) => {
      const img = new Image();
      img.onerror = () => reject(new Error('Format gambar tidak valid.'));
      img.onload = () => {
        const canvas = document.createElement('canvas');
        let { width, height } = img;
        if (width > maxWidth) {
          height = Math.round((height * maxWidth) / width);
          width = maxWidth;
        }
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, width, height);
        const mimeType = file.type === 'image/png' ? 'image/png' : 'image/jpeg';
        const dataUrl = canvas.toDataURL(mimeType, quality);
        resolve(dataUrl);
      };
      img.src = event.target.result;
    };
    reader.readAsDataURL(file);
  });
};

/**
 * Menghasilkan kode unik laporan pertemuan
 */
const generateKodeLaporan = (tahunAjaran = '2026/2027', nomor = 1) => {
  const thn = tahunAjaran.replace('/', '').slice(0, 4);
  const rand = Math.random().toString(36).substring(2, 6).toUpperCase();
  const num = String(nomor).padStart(3, '0');
  return `GW-${thn}-${num}-${rand}`;
};

/**
 * Format tanggal Indonesia lengkap
 */
const formatTanggalID = (dateStr) => {
  if (!dateStr) return '-';
  try {
    const date = new Date(dateStr + 'T00:00:00');
    return date.toLocaleDateString('id-ID', {
      day: 'numeric',
      month: 'long',
      year: 'numeric',
    });
  } catch {
    return dateStr;
  }
};

/**
 * Generator Deskripsi Laporan Otomatis (Formal, Objektif, Positif, Tanpa Mengarang Fakta)
 */
const generateFormalNarrative = (meeting, studentsMap) => {
  const p = meeting.pemantauan || createEmptyPemantauan();
  const t = meeting.topikDetail || createEmptyTopik();
  const studentNames = (meeting.studentIds || [])
    .map((id) => studentsMap[id]?.nama)
    .filter(Boolean);
  const subjek =
    studentNames.length === 1
      ? `peserta didik atas nama ${studentNames[0]}`
      : studentNames.length > 1
      ? `${studentNames.length} peserta didik binaan (${studentNames.join(', ')})`
      : 'peserta didik binaan';

  // 1. Deskripsi Perkembangan Siswa (hanya dari aspek yang diisi)
  const aspekTerisi = [];
  ASPEK_PEMANTAUAN.forEach((asp) => {
    const val = p[asp.key];
    if (val && val.deskripsi && val.deskripsi.trim()) {
      aspekTerisi.push(
        `Pada aspek ${asp.label.toLowerCase()}, ${val.deskripsi.trim().replace(/\.$/, '')}.`
      );
    }
  });
  const deskripsiPerkembangan =
    aspekTerisi.length > 0
      ? `Berdasarkan hasil pembinaan dan pemantauan terhadap ${subjek} pada pertemuan ke-${meeting.nomorPertemuan || 1} tanggal ${formatTanggalID(meeting.tanggal)}, diperoleh gambaran perkembangan sebagai berikut. ${aspekTerisi.join(' ')}`
      : `Pemantauan terhadap ${subjek} pada pertemuan ke-${meeting.nomorPertemuan || 1} telah dilaksanakan sesuai jadwal. Belum terdapat catatan deskripsi aspek perkembangan yang diinput pada formulir pemantauan.`;

  // 2. Ringkasan Hasil Pemantauan
  const ringkasanParts = [];
  if (meeting.topikUtama?.trim()) {
    ringkasanParts.push(`Kegiatan pembinaan berfokus pada topik "${meeting.topikUtama.trim()}".`);
  }
  if (t.permasalahanKebutuhan?.trim()) {
    ringkasanParts.push(`Hal yang menjadi kebutuhan atau perhatian utama meliputi: ${t.permasalahanKebutuhan.trim().replace(/\.$/, '')}.`);
  }
  if (t.hasilDiskusi?.trim()) {
    ringkasanParts.push(`Melalui sesi diskusi bersama, diperoleh hasil bahwa ${t.hasilDiskusi.trim().replace(/\.$/, '')}.`);
  }
  if (t.potensiPerkembangan?.trim()) {
    ringkasanParts.push(`Selain itu, teridentifikasi potensi dan perkembangan positif berupa ${t.potensiPerkembangan.trim().replace(/\.$/, '')}.`);
  }
  const ringkasanPemantauan =
    ringkasanParts.length > 0
      ? ringkasanParts.join(' ')
      : `Pertemuan pembinaan ${meeting.jenisPertemuan || 'Individu'} telah terlaksana secara kondusif dan terarah bersama ${subjek}.`;

  // 3. Deskripsi Tindak Lanjut
  const tlParts = [];
  ASPEK_PEMANTAUAN.forEach((asp) => {
    const val = p[asp.key];
    if (val && val.tindakLanjut && val.tindakLanjut.trim()) {
      tlParts.push(`Untuk aspek ${asp.label.toLowerCase()}, langkah yang dilakukan adalah ${val.tindakLanjut.trim().replace(/\.$/, '')}.`);
    }
  });
  if (t.rencanaGuruWali?.trim()) {
    tlParts.push(`Secara khusus, guru wali merencanakan langkah pendampingan berupa ${t.rencanaGuruWali.trim().replace(/\.$/, '')}.`);
  }
  if (t.koordinasiOrtu?.trim()) {
    tlParts.push(`Koordinasi bersama orang tua/wali dilaksanakan terkait ${t.koordinasiOrtu.trim().replace(/\.$/, '')}.`);
  }
  if (t.koordinasiMapelBK?.trim()) {
    tlParts.push(`Sinergi dengan guru mata pelajaran maupun Bimbingan dan Konseling (BK) diarahkan pada ${t.koordinasiMapelBK.trim().replace(/\.$/, '')}.`);
  }
  const deskripsiTindakLanjut =
    tlParts.length > 0
      ? tlParts.join(' ')
      : 'Guru wali akan terus melakukan pendampingan dan pemantauan secara berkala guna mendukung perkembangan optimal peserta didik.';

  // 4. Kesimpulan Pembinaan
  const kesimpulanParts = [];
  if (t.ringkasanHasil?.trim()) {
    kesimpulanParts.push(t.ringkasanHasil.trim().replace(/\.$/, '') + '.');
  }
  if (t.catatanPenting?.trim()) {
    kesimpulanParts.push(`Catatan penting yang perlu diperhatikan yaitu ${t.catatanPenting.trim().replace(/\.$/, '')}.`);
  }
  const kesimpulanPembinaan =
    kesimpulanParts.length > 0
      ? kesimpulanParts.join(' ')
      : `Kegiatan pembinaan terhadap ${subjek} berjalan dengan baik dan menjadi dasar evaluasi pendampingan pada periode berikutnya.`;

  // 5. Rekomendasi Pendampingan Berikutnya
  const rekParts = [];
  if (t.rekomendasiSiswa?.trim()) {
    rekParts.push(`Peserta didik direkomendasikan untuk ${t.rekomendasiSiswa.trim().replace(/\.$/, '')}.`);
  }
  if (t.targetBerikutnya?.trim()) {
    rekParts.push(`Target perkembangan yang diharapkan pada pertemuan berikutnya adalah ${t.targetBerikutnya.trim().replace(/\.$/, '')}.`);
  }
  if (t.rencanaPemantauanSelanjutnya?.trim()) {
    rekParts.push(`Agenda pemantauan lanjutan direncanakan untuk ${t.rencanaPemantauanSelanjutnya.trim().replace(/\.$/, '')}.`);
  }
  const rekomendasiBerikutnya =
    rekParts.length > 0
      ? rekParts.join(' ')
      : 'Pendampingan berkelanjutan akan tetap dilaksanakan pada pertemuan berikutnya guna memantau konsistensi perkembangan peserta didik.';

  return {
    deskripsiPerkembangan,
    ringkasanPemantauan,
    deskripsiTindakLanjut,
    kesimpulanPembinaan,
    rekomendasiBerikutnya,
  };
};

/**
 * Memuat library SheetJS (xlsx) dari CDN untuk impor/ekspor Excel .xlsx nyata
 */
const loadSheetJS = () => {
  return new Promise((resolve) => {
    if (window.XLSX) return resolve(window.XLSX);
    const script = document.createElement('script');
    script.src = 'https://cdn.sheetjs.com/xlsx-0.20.1/package/dist/xlsx.full.min.js';
    script.async = true;
    script.onload = () => resolve(window.XLSX || null);
    script.onerror = () => resolve(null);
    document.head.appendChild(script);
  });
};

/**
 * Parser CSV sederhana sebagai fallback bila offline
 */
const parseCSVText = (text) => {
  const lines = text.split(/\r?\n/).filter((l) => l.trim());
  return lines.map((line) => {
    const result = [];
    let current = '';
    let inQuotes = false;
    for (let i = 0; i < line.length; i++) {
      const char = line[i];
      if (char === '"') {
        inQuotes = !inQuotes;
      } else if ((char === ',' || char === ';') && !inQuotes) {
        result.push(current.trim());
        current = '';
      } else {
        current += char;
      }
    }
    result.push(current.trim());
    return result;
  });
};

/**
 * Membangun HTML Dokumen Laporan Resmi A4 (6 Halaman+) untuk Cetak/PDF & Ekspor Word
 */
const buildOfficialReportHTML = ({
  meeting,
  school,
  guru,
  studentsMap,
  options = {},
}) => {
  const {
    fontFamily = 'Times New Roman',
    fontSize = '12pt',
    includeKepsek = true,
    penutupText = '',
    keteranganTambahanLampiran = '',
  } = options;

  const p = meeting.pemantauan || createEmptyPemantauan();
  const t = meeting.topikDetail || createEmptyTopik();
  const d = meeting.deskripsiOtomatis || createEmptyDeskripsiOtomatis();
  const attendance = meeting.daftarHadir || [];
  const photos = (meeting.dokumentasi || []).filter((f) => f.includeInReport !== false);

  const participantList = (meeting.studentIds || [])
    .map((id) => studentsMap[id])
    .filter(Boolean);

  const namaSiswaText =
    participantList.length === 1
      ? `${participantList[0].nama} (NIS/NISN: ${participantList[0].nis || '-'})`
      : participantList.length > 1
      ? participantList.map((s, i) => `${i + 1}. ${s.nama} (${s.kelas || '-'})`).join('<br/>')
      : '-';

  const defaultPenutup = `Demikian laporan kegiatan pembinaan dan pemantauan peserta didik ini disusun secara objektif berdasarkan hasil pertemuan dan observasi yang telah dilaksanakan. Laporan ini diharapkan dapat menjadi bahan evaluasi, dokumentasi resmi sekolah, serta acuan tindak lanjut pendampingan peserta didik secara berkelanjutan demi terwujudnya perkembangan akademik, karakter, sosial-emosional, kedisiplinan, serta potensi dan minat peserta didik secara optimal.`;

  const escapeHtml = (str = '') =>
    String(str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/\n/g, '<br/>');

  const logoImg = school.logoBase64
    ? `<img src="${school.logoBase64}" alt="Logo Sekolah" style="width:95px;height:95px;object-fit:contain;margin-bottom:14px;" />`
    : `<div style="width:88px;height:88px;border:2px solid #0f2942;border-radius:50%;margin:0 auto 14px;display:flex;align-items:center;justify-content:center;font-weight:bold;color:#0f2942;font-size:13pt;">SMA</div>`;

  const headerRunning = `
    <div class="doc-header">
      <div style="font-weight:bold;font-size:10pt;color:#0f2942;">${escapeHtml(school.namaSekolah)}</div>
      <div style="font-size:8.5pt;color:#475569;">Laporan Pembinaan &amp; Pemantauan Guru Wali | Kode: ${escapeHtml(meeting.kodeLaporan || '-')}</div>
    </div>
  `;

  const footerRunning = (pageNum) => `
    <div class="doc-footer">
      <span>${escapeHtml(school.namaDinas)}</span>
      <span>Halaman ${pageNum}</span>
    </div>
  `;

  return `<!DOCTYPE html>
<html lang="id" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40">
<head>
  <meta charset="UTF-8" />
  <title>Laporan Guru Wali - ${escapeHtml(meeting.kodeLaporan || '')}</title>
  <style>
    @page {
      size: A4 portrait;
      margin: 20mm 20mm 20mm 25mm;
    }
    body {
      font-family: '${fontFamily}', serif;
      font-size: ${fontSize};
      line-height: 1.5;
      color: #111827;
      margin: 0;
      padding: 0;
      background: #ffffff;
    }
    .page {
      page-break-after: always;
      position: relative;
      min-height: 245mm;
      box-sizing: border-box;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .page:last-child {
      page-break-after: auto;
    }
    .page-content {
      flex: 1;
    }
    .doc-header {
      border-bottom: 2px solid #0f2942;
      padding-bottom: 6px;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
    }
    .doc-footer {
      border-top: 1px solid #cbd5e1;
      padding-top: 6px;
      margin-top: 20px;
      font-size: 9pt;
      color: #64748b;
      display: flex;
      justify-content: space-between;
    }
    .cover-box {
      border: 3px double #0f2942;
      padding: 36px 28px;
      text-align: center;
      min-height: 235mm;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-sizing: border-box;
    }
    .cover-title {
      font-size: 18pt;
      font-weight: bold;
      color: #0f2942;
      letter-spacing: 0.5px;
      margin: 18px 0 8px;
      text-transform: uppercase;
    }
    .cover-divider {
      width: 120px;
      height: 3px;
      background: #c59b27;
      margin: 12px auto 24px;
    }
    .cover-meta {
      margin: 20px auto;
      width: 82%;
      text-align: left;
      border-collapse: collapse;
    }
    .cover-meta td {
      padding: 6px 8px;
      vertical-align: top;
      font-size: ${fontSize};
    }
    h2.section-title {
      font-size: 13pt;
      font-weight: bold;
      color: #0f2942;
      text-transform: uppercase;
      border-bottom: 1.5px solid #c59b27;
      padding-bottom: 4px;
      margin: 0 0 14px;
    }
    h3.sub-title {
      font-size: ${fontSize};
      font-weight: bold;
      color: #0f2942;
      margin: 12px 0 4px;
    }
    table.formal-table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0 14px;
      font-size: 11pt;
    }
    table.formal-table th,
    table.formal-table td {
      border: 1px solid #334155;
      padding: 7px 8px;
      vertical-align: top;
      text-align: left;
    }
    table.formal-table th {
      background-color: #0f2942;
      color: #ffffff;
      font-weight: bold;
      text-align: center;
    }
    table.info-table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
    }
    table.info-table td {
      padding: 6px 8px;
      vertical-align: top;
      border-bottom: 1px solid #e2e8f0;
    }
    .narrative-box {
      background: #f8fafc;
      border-left: 3px solid #0f2942;
      padding: 10px 14px;
      margin: 8px 0 14px;
      text-align: justify;
    }
    .sig-table {
      width: 100%;
      margin-top: 38px;
      border-collapse: collapse;
    }
    .sig-table td {
      width: 50%;
      text-align: center;
      vertical-align: top;
      padding: 4px 12px;
    }
    .photo-grid {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }
    .photo-grid td {
      width: 50%;
      padding: 8px;
      vertical-align: top;
      text-align: center;
      border: 1px solid #cbd5e1;
    }
    .photo-grid img {
      max-width: 100%;
      max-height: 210px;
      object-fit: contain;
      display: block;
      margin: 0 auto 6px;
    }
    @media print {
      body { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    }
  </style>
</head>
<body>

  <!-- HALAMAN 1: COVER -->
  <div class="page">
    <div class="cover-box">
      <div>
        ${logoImg}
        <div style="font-size:11pt;font-weight:bold;text-transform:uppercase;color:#334155;">
          PEMERINTAH PROVINSI LAMPUNG<br/>
          ${escapeHtml(school.namaDinas)}
        </div>
        <div style="font-size:14pt;font-weight:bold;color:#0f2942;margin-top:4px;text-transform:uppercase;">
          ${escapeHtml(school.namaSekolah)}
        </div>
      </div>

      <div>
        <div class="cover-title">
          LAPORAN KEGIATAN PEMBINAAN DAN PEMANTAUAN PESERTA DIDIK
        </div>
        <div style="font-size:11.5pt;color:#475569;font-weight:bold;">
          PROGRAM GURU WALI SEKOLAH MENENGAH ATAS (SMA)
        </div>
        <div class="cover-divider"></div>

        <table class="cover-meta">
          <tr>
            <td style="width:38%;font-weight:bold;">Kode Laporan</td>
            <td style="width:4%;">:</td>
            <td>${escapeHtml(meeting.kodeLaporan || '-')}</td>
          </tr>
          <tr>
            <td style="font-weight:bold;">Nama Guru Wali</td>
            <td>:</td>
            <td>${escapeHtml(guru?.nama || meeting.namaGuruWali || '-')}</td>
          </tr>
          <tr>
            <td style="font-weight:bold;">Kelas Binaan</td>
            <td>:</td>
            <td>${escapeHtml(meeting.kelas || guru?.kelas || '-')}</td>
          </tr>
          <tr>
            <td style="font-weight:bold;">Fase Pembelajaran</td>
            <td>:</td>
            <td>Fase ${escapeHtml(meeting.fase || guru?.fase || 'E')}</td>
          </tr>
          <tr>
            <td style="font-weight:bold;">Semester / Tahun Ajaran</td>
            <td>:</td>
            <td>${escapeHtml(meeting.semester || school.semesterAktif)} / ${escapeHtml(meeting.tahunAjaran || school.tahunAjaranAktif)}</td>
          </tr>
          <tr>
            <td style="font-weight:bold;">Pertemuan Ke-</td>
            <td>:</td>
            <td>${escapeHtml(String(meeting.nomorPertemuan || 1))} (${formatTanggalID(meeting.tanggal)})</td>
          </tr>
        </table>
      </div>

      <div style="border-top:2px solid #0f2942;padding-top:14px;">
        <div style="font-weight:bold;color:#0f2942;text-transform:uppercase;font-size:11.5pt;">
          ${escapeHtml(school.namaSekolah)}
        </div>
        <div style="font-size:10.5pt;color:#334155;">
          ${escapeHtml(school.namaDinas)}
        </div>
        <div style="font-size:10.5pt;color:#475569;margin-top:2px;">
          Tahun Pelajaran ${escapeHtml(meeting.tahunAjaran || school.tahunAjaranAktif)}
        </div>
      </div>
    </div>
  </div>

  <!-- HALAMAN 2: IDENTITAS DAN INFORMASI PERTEMUAN -->
  <div class="page">
    <div class="page-content">
      ${headerRunning}
      <h2 class="section-title">I. Identitas Sekolah dan Informasi Pertemuan</h2>
      <table class="info-table">
        <tr><td style="width:34%;font-weight:bold;">Nama Sekolah</td><td style="width:3%;">:</td><td>${escapeHtml(school.namaSekolah)}</td></tr>
        <tr><td style="font-weight:bold;">Dinas Pendidikan</td><td>:</td><td>${escapeHtml(school.namaDinas)}</td></tr>
        <tr><td style="font-weight:bold;">Nama Guru Wali</td><td>:</td><td>${escapeHtml(guru?.nama || meeting.namaGuruWali || '-')}</td></tr>
        <tr><td style="font-weight:bold;">NIP Guru Wali</td><td>:</td><td>${escapeHtml(guru?.nip || '-')}</td></tr>
        <tr><td style="font-weight:bold;">Kelas / Fase Pembelajaran</td><td>:</td><td>${escapeHtml(meeting.kelas || guru?.kelas || '-')} / Fase ${escapeHtml(meeting.fase || guru?.fase || 'E')}</td></tr>
        <tr><td style="font-weight:bold;">Tahun Ajaran &amp; Semester</td><td>:</td><td>${escapeHtml(meeting.tahunAjaran || school.tahunAjaranAktif)} — Semester ${escapeHtml(meeting.semester || school.semesterAktif)}</td></tr>
        <tr><td style="font-weight:bold;">Nomor Pertemuan</td><td>:</td><td>Pertemuan Ke-${escapeHtml(String(meeting.nomorPertemuan || 1))}</td></tr>
        <tr><td style="font-weight:bold;">Tanggal Pertemuan</td><td>:</td><td>${formatTanggalID(meeting.tanggal)}</td></tr>
        <tr><td style="font-weight:bold;">Jenis Pertemuan</td><td>:</td><td>${escapeHtml(meeting.jenisPertemuan || 'Individu')}</td></tr>
        <tr><td style="font-weight:bold;">Tempat Pelaksanaan</td><td>:</td><td>${escapeHtml(meeting.tempat || '-')}</td></tr>
        <tr><td style="font-weight:bold;">Topik Utama Pembinaan</td><td>:</td><td>${escapeHtml(meeting.topikUtama || '-')}</td></tr>
        <tr><td style="font-weight:bold;">Peserta Didik Binaan</td><td>:</td><td>${namaSiswaText}</td></tr>
      </table>

      ${
        d.deskripsiPerkembangan
          ? `<h3 class="sub-title" style="margin-top:20px;">Ringkasan Eksekutif Perkembangan Peserta Didik</h3>
             <div class="narrative-box">${escapeHtml(d.deskripsiPerkembangan)}</div>`
          : ''
      }
    </div>
    ${footerRunning(2)}
  </div>

  <!-- HALAMAN 3: HASIL PEMANTAUAN PERKEMBANGAN -->
  <div class="page">
    <div class="page-content">
      ${headerRunning}
      <h2 class="section-title">II. Hasil Pemantauan Perkembangan Peserta Didik</h2>
      <p style="margin-top:0;text-align:justify;">
        Berikut adalah catatan hasil pemantauan perkembangan peserta didik pada lima aspek pembinaan utama yang dilaksanakan oleh Guru Wali:
      </p>
      <table class="formal-table">
        <thead>
          <tr>
            <th style="width:18%;">Aspek Pemantauan</th>
            <th style="width:32%;">Deskripsi Perkembangan</th>
            <th style="width:30%;">Tindak Lanjut yang Dilakukan</th>
            <th style="width:20%;">Keterangan Tambahan</th>
          </tr>
        </thead>
        <tbody>
          ${ASPEK_PEMANTAUAN.map((asp) => {
            const val = p[asp.key] || {};
            return `
              <tr>
                <td style="font-weight:bold;color:#0f2942;">${escapeHtml(asp.label)}</td>
                <td>${val.deskripsi?.trim() ? escapeHtml(val.deskripsi) : '-'}</td>
                <td>${val.tindakLanjut?.trim() ? escapeHtml(val.tindakLanjut) : '-'}</td>
                <td>${val.keterangan?.trim() ? escapeHtml(val.keterangan) : '-'}</td>
              </tr>
            `;
          }).join('')}
        </tbody>
      </table>
      ${
        d.ringkasanPemantauan
          ? `<h3 class="sub-title">Ringkasan Hasil Pemantauan</h3>
             <div class="narrative-box">${escapeHtml(d.ringkasanPemantauan)}</div>`
          : ''
      }
    </div>
    ${footerRunning(3)}
  </div>

  <!-- HALAMAN 4: TOPIK PEMBAHASAN DAN TINDAK LANJUT -->
  <div class="page">
    <div class="page-content">
      ${headerRunning}
      <h2 class="section-title">III. Topik Pembahasan dan Tindak Lanjut</h2>

      <h3 class="sub-title">1. Topik yang Dibahas</h3>
      <p style="margin:2px 0 8px;text-align:justify;">
        <strong>Topik Utama:</strong> ${escapeHtml(meeting.topikUtama || '-')}<br/>
        <strong>Permasalahan / Kebutuhan Siswa:</strong> ${escapeHtml(t.permasalahanKebutuhan || '-')}<br/>
        <strong>Hal-hal yang Menjadi Perhatian:</strong> ${escapeHtml(t.halPerhatian || '-')}
      </p>

      <h3 class="sub-title">2. Hasil Pembahasan</h3>
      <p style="margin:2px 0 8px;text-align:justify;">
        <strong>Hasil Diskusi dengan Siswa:</strong> ${escapeHtml(t.hasilDiskusi || '-')}<br/>
        <strong>Potensi dan Perkembangan Siswa:</strong> ${escapeHtml(t.potensiPerkembangan || '-')}
      </p>

      <h3 class="sub-title">3. Tindak Lanjut yang Dilakukan</h3>
      <p style="margin:2px 0 8px;text-align:justify;">
        <strong>Rencana Tindakan Guru Wali:</strong> ${escapeHtml(t.rencanaGuruWali || '-')}<br/>
        <strong>Rekomendasi kepada Siswa:</strong> ${escapeHtml(t.rekomendasiSiswa || '-')}<br/>
        <strong>Koordinasi dengan Orang Tua / Wali:</strong> ${escapeHtml(t.koordinasiOrtu || '-')}<br/>
        <strong>Koordinasi dengan Guru Mapel / BK:</strong> ${escapeHtml(t.koordinasiMapelBK || '-')}
      </p>
      ${
        d.deskripsiTindakLanjut
          ? `<div class="narrative-box">${escapeHtml(d.deskripsiTindakLanjut)}</div>`
          : ''
      }

      <h3 class="sub-title">4. Rencana Tindak Lanjut Berikutnya</h3>
      <p style="margin:2px 0 8px;text-align:justify;">
        <strong>Target Perkembangan Pertemuan Berikutnya:</strong> ${escapeHtml(t.targetBerikutnya || '-')}<br/>
        <strong>Rencana Pemantauan Selanjutnya:</strong> ${escapeHtml(t.rencanaPemantauanSelanjutnya || '-')}
      </p>

      <h3 class="sub-title">5. Kesimpulan Pertemuan</h3>
      <p style="margin:2px 0 8px;text-align:justify;">
        ${escapeHtml(d.kesimpulanPembinaan || t.ringkasanHasil || '-')}
        ${t.catatanPenting ? `<br/><strong>Catatan Penting:</strong> ${escapeHtml(t.catatanPenting)}` : ''}
      </p>
    </div>
    ${footerRunning(4)}
  </div>

  <!-- HALAMAN 5: PENUTUP -->
  <div class="page">
    <div class="page-content">
      ${headerRunning}
      <h2 class="section-title">IV. Penutup</h2>
      <p style="text-align:justify;text-indent:32px;margin-top:14px;">
        ${escapeHtml(penutupText || defaultPenutup)}
      </p>
      ${
        d.rekomendasiBerikutnya
          ? `<p style="text-align:justify;text-indent:32px;">${escapeHtml(d.rekomendasiBerikutnya)}</p>`
          : ''
      }

      <table class="sig-table">
        <tr>
          <td>
            ${
              includeKepsek
                ? `Mengetahui,<br/>Kepala ${escapeHtml(school.namaSekolah)}<br/><br/><br/><br/>
                   <strong><u>${escapeHtml(school.namaKepalaSekolah || '..........................................')}</u></strong><br/>
                   NIP. ${escapeHtml(school.nipKepalaSekolah || '..........................................')}`
                : ''
            }
          </td>
          <td>
            ${escapeHtml(school.kotaKabupaten || 'Bandar Lampung')}, ${formatTanggalID(meeting.tanggal)}<br/>
            Guru Wali,<br/><br/><br/><br/>
            <strong><u>${escapeHtml(guru?.nama || meeting.namaGuruWali || '..........................................')}</u></strong><br/>
            ${guru?.nip ? `NIP. ${escapeHtml(guru.nip)}` : 'NIP. -'}
          </td>
        </tr>
      </table>
    </div>
    ${footerRunning(5)}
  </div>

  <!-- HALAMAN 6: LAMPIRAN DAFTAR HADIR & DOKUMENTASI -->
  <div class="page">
    <div class="page-content">
      ${headerRunning}
      <h2 class="section-title">V. Lampiran</h2>

      <h3 class="sub-title">Lampiran 1. Daftar Hadir Pertemuan Pembinaan</h3>
      <table class="formal-table">
        <thead>
          <tr>
            <th style="width:7%;">No</th>
            <th style="width:31%;">Nama Peserta Didik</th>
            <th style="width:14%;">Kelas</th>
            <th style="width:14%;">Kehadiran</th>
            <th style="width:16%;">Paraf</th>
            <th style="width:18%;">Keterangan</th>
          </tr>
        </thead>
        <tbody>
          ${
            attendance.length > 0
              ? attendance
                  .map(
                    (row, idx) => `
              <tr>
                <td style="text-align:center;">${idx + 1}</td>
                <td>${escapeHtml(row.nama)}</td>
                <td style="text-align:center;">${escapeHtml(row.kelas || '-')}</td>
                <td style="text-align:center;font-weight:bold;">${escapeHtml(row.status || 'Hadir')}</td>
                <td style="height:26px;"></td>
                <td>${escapeHtml(row.keterangan || '-')}</td>
              </tr>
            `
                  )
                  .join('')
              : `<tr><td colspan="6" style="text-align:center;color:#64748b;">Belum ada data daftar hadir yang diisi.</td></tr>`
          }
        </tbody>
      </table>

      <h3 class="sub-title" style="margin-top:18px;">Lampiran 2. Dokumentasi Foto Kegiatan</h3>
      ${
        photos.length > 0
          ? `<table class="photo-grid">
              ${Array.from({ length: Math.ceil(photos.length / 2) })
                .map((_, rIdx) => {
                  const f1 = photos[rIdx * 2];
                  const f2 = photos[rIdx * 2 + 1];
                  return `<tr>
                    <td>
                      <img src="${f1.dataUrl}" alt="Foto ${rIdx * 2 + 1}" />
                      <div style="font-size:9.5pt;color:#334155;"><strong>Foto ${rIdx * 2 + 1}:</strong> ${escapeHtml(f1.caption || 'Dokumentasi kegiatan pembinaan')}</div>
                    </td>
                    <td>
                      ${
                        f2
                          ? `<img src="${f2.dataUrl}" alt="Foto ${rIdx * 2 + 2}" />
                             <div style="font-size:9.5pt;color:#334155;"><strong>Foto ${rIdx * 2 + 2}:</strong> ${escapeHtml(f2.caption || 'Dokumentasi kegiatan pembinaan')}</div>`
                          : ''
                      }
                    </td>
                  </tr>`;
                })
                .join('')}
            </table>`
          : `<p style="color:#64748b;font-style:italic;">Tidak ada dokumentasi foto yang dilampirkan pada pertemuan ini.</p>`
      }

      ${
        keteranganTambahanLampiran?.trim()
          ? `<h3 class="sub-title" style="margin-top:16px;">Lampiran 3. Keterangan Tambahan</h3>
             <p style="text-align:justify;">${escapeHtml(keteranganTambahanLampiran)}</p>`
          : ''
      }
    </div>
    ${footerRunning(6)}
  </div>

</body>
</html>`;
};

/**
 * Membuka jendela cetak resmi A4 (untuk Cetak Langsung atau Simpan sebagai PDF)
 */
const printHTMLDocument = (htmlContent) => {
  const printWin = window.open('', '_blank', 'width=900,height=700');
  if (!printWin) return false;
  printWin.document.open();
  printWin.document.write(htmlContent);
  printWin.document.close();
  printWin.focus();
  setTimeout(() => {
    printWin.print();
  }, 450);
  return true;
};

/**
 * Mengunduh Dokumen Word (.doc yang kompatibel penuh dengan MS Word / LibreOffice)
 */
const downloadWordDocument = (htmlContent, filename = 'Laporan_Guru_Wali.doc') => {
  const blob = new Blob(['\ufeff', htmlContent], {
    type: 'application/msword;charset=utf-8',
  });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename.endsWith('.doc') || filename.endsWith('.docx') ? filename : `${filename}.doc`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
};

// ============================================================================
// 4. KOMPONEN UI REUSABLE (TOAST, MODAL KONFIRMASI, STAT CARD)
// ============================================================================
const ToastNotification = ({ toast, onClose }) => {
  if (!toast) return null;
  const isError = toast.type === 'error';
  return (
    <div
      className={`fixed bottom-5 right-5 z-50 flex items-center gap-3 px-4 py-3 rounded-xl shadow-2xl border transition-all max-w-md ${
        isError
          ? 'bg-red-50 border-red-200 text-red-900'
          : 'bg-[#0f2942] border-amber-400/50 text-white'
      }`}
    >
      {isError ? (
        <AlertCircle className="w-5 h-5 text-red-600 shrink-0" />
      ) : (
        <CheckCircle2 className="w-5 h-5 text-amber-400 shrink-0" />
      )}
      <span className="text-sm font-medium">{toast.message}</span>
      <button onClick={onClose} className="ml-2 opacity-70 hover:opacity-100">
        <X className="w-4 h-4" />
      </button>
    </div>
  );
};

const ConfirmModal = ({ config, onCancel, onConfirm }) => {
  if (!config) return null;
  return (
    <div className="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
      <div className="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 border border-slate-200">
        <div className="flex items-start gap-3">
          <div className="p-2.5 rounded-full bg-red-100 text-red-600 shrink-0">
            <AlertCircle className="w-6 h-6" />
          </div>
          <div>
            <h3 className="text-lg font-bold text-slate-900">{config.title}</h3>
            <p className="text-sm text-slate-600 mt-1">{config.message}</p>
          </div>
        </div>
        <div className="flex justify-end gap-3 mt-6">
          <button
            onClick={onCancel}
            className="px-4 py-2 rounded-lg text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 transition"
          >
            Batal
          </button>
          <button
            onClick={onConfirm}
            className="px-4 py-2 rounded-lg text-sm font-semibold text-white bg-red-600 hover:bg-red-700 transition shadow-sm"
          >
            {config.confirmLabel || 'Ya, Lanjutkan'}
          </button>
        </div>
      </div>
    </div>
  );
};

const StatCard = ({ title, value, subtitle, icon: Icon, accent = 'navy' }) => {
  const styles = {
    navy: 'bg-[#0f2942] text-white',
    gold: 'bg-amber-500 text-white',
    emerald: 'bg-emerald-600 text-white',
    sky: 'bg-sky-600 text-white',
  };
  return (
    <div className="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md transition flex items-start justify-between">
      <div>
        <p className="text-xs font-semibold uppercase tracking-wider text-slate-500">{title}</p>
        <p className="text-2xl sm:text-3xl font-bold text-[#0f2942] mt-1">{value}</p>
        {subtitle && <p className="text-xs text-slate-500 mt-1">{subtitle}</p>}
      </div>
      <div className={`p-3 rounded-xl shadow-sm ${styles[accent] || styles.navy}`}>
        <Icon className="w-5 h-5" />
      </div>
    </div>
  );
};

// ============================================================================
// 5. PORTAL KEAMANAN / LOGIN GURU WALI
// ============================================================================
const LoginPortal = ({ school, securityConfig, onUnlock }) => {
  const [pinInput, setPinInput] = useState('');
  const [error, setError] = useState('');

  const expectedPin = securityConfig?.pin || '123456';

  const handleSubmit = (e) => {
    e.preventDefault();
    if (pinInput.trim() === expectedPin) {
      setError('');
      onUnlock();
    } else {
      setError('PIN Akses tidak sesuai. Gunakan PIN yang telah diatur (default: 123456).');
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-[#0a1d31] via-[#0f2942] to-[#1a3f66] flex items-center justify-center p-4">
      <div className="bg-white rounded-3xl shadow-2xl max-w-md w-full overflow-hidden border border-amber-400/30">
        <div className="bg-[#0f2942] p-6 text-center border-b-4 border-amber-400">
          {school.logoBase64 ? (
            <img
              src={school.logoBase64}
              alt="Logo"
              className="w-16 h-16 mx-auto object-contain mb-3 bg-white rounded-full p-1"
            />
          ) : (
            <div className="w-16 h-16 mx-auto mb-3 rounded-full bg-amber-400/20 border-2 border-amber-400 flex items-center justify-center text-amber-300">
              <ShieldCheck className="w-8 h-8" />
            </div>
          )}
          <h1 className="text-lg font-bold text-white tracking-wide">
            GENERATOR LAPORAN GURU WALI SMA
          </h1>
          <p className="text-xs text-amber-300 mt-1">{school.namaSekolah}</p>
        </div>

        <form onSubmit={handleSubmit} className="p-6 space-y-4">
          <div className="text-center">
            <h2 className="text-base font-bold text-slate-800">Akses Terbatas Guru Wali</h2>
            <p className="text-xs text-slate-500 mt-1">
              Data perkembangan peserta didik bersifat rahasia. Masukkan PIN Akses untuk masuk ke sistem.
            </p>
          </div>

          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1.5">
              PIN Akses Guru Wali
            </label>
            <div className="relative">
              <Lock className="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2" />
              <input
                type="password"
                value={pinInput}
                onChange={(e) => setPinInput(e.target.value)}
                placeholder="Masukkan PIN (default: 123456)"
                className="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-300 focus:border-[#0f2942] focus:ring-2 focus:ring-[#0f2942]/20 outline-none text-sm"
                autoFocus
              />
            </div>
            {error && <p className="text-xs text-red-600 mt-1.5">{error}</p>}
          </div>

          <button
            type="submit"
            className="w-full py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white font-semibold text-sm shadow-md transition flex items-center justify-center gap-2"
          >
            <ShieldCheck className="w-4 h-4 text-amber-400" />
            Masuk ke Aplikasi
          </button>

          <p className="text-[11px] text-center text-slate-400 pt-2">
            {school.namaDinas} • Penyimpanan Cloud Terenkripsi
          </p>
        </form>
      </div>
    </div>
  );
};

// ============================================================================
// 6. APLIKASI UTAMA (SINGLE PAGE APPLICATION)
// ============================================================================
class AppErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, errorMessage: '' };
  }
  static getDerivedStateFromError(error) {
    return { hasError: true, errorMessage: error?.message || 'Terjadi kesalahan pada tampilan.' };
  }
  render() {
    if (this.state.hasError) {
      return (
        <div className="min-h-screen bg-slate-50 flex items-center justify-center p-6">
          <div className="bg-white border border-red-200 rounded-2xl shadow-lg p-6 max-w-md w-full text-center space-y-3">
            <AlertCircle className="w-10 h-10 text-red-600 mx-auto" />
            <h2 className="text-lg font-bold text-[#0f2942]">Terjadi Kendala Tampilan</h2>
            <p className="text-xs text-slate-600">{this.state.errorMessage}</p>
            <button
              onClick={() => this.setState({ hasError: false, errorMessage: '' })}
              className="px-4 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold"
            >
              Muat Ulang Aplikasi
            </button>
          </div>
        </div>
      );
    }
    return this.props.children;
  }
}

function GuruWaliApp() {
  // --- Database & Status States ---
  const [user] = useState({ uid: 'GURU-WALI-PERMANEN-DB' });
  const [authReady, setAuthReady] = useState(false);
  const [syncStatus, setSyncStatus] = useState('Memuat Database...');

  // --- Data Collections (tersimpan permanen di IndexedDB) ---
  const [school, setSchool] = useState(DEFAULT_SCHOOL_IDENTITY);
  const [securityConfig, setSecurityConfig] = useState({ lockEnabled: false, pin: '123456' });
  const [isUnlocked, setIsUnlocked] = useState(true);
  const [gurus, setGurus] = useState([]);
  const [students, setStudents] = useState([]);
  const [meetings, setMeetings] = useState([]);
  const [templates, setTemplates] = useState([]);

  // --- UI & Navigation States ---
  const [activeMenu, setActiveMenu] = useState('dashboard');
  const [sidebarOpen, setSidebarOpen] = useState(false);
  const [selectedMeetingId, setSelectedMeetingId] = useState('');
  const [toast, setToast] = useState(null);
  const [confirmModal, setConfirmModal] = useState(null);

  // Toast helper
  const showToast = useCallback((message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 4000);
  }, []);

  // Confirm helper
  const askConfirm = useCallback((title, message, onConfirm, confirmLabel = 'Ya, Hapus') => {
    setConfirmModal({
      title,
      message,
      confirmLabel,
      onConfirm: () => {
        setConfirmModal(null);
        onConfirm();
      },
    });
  }, []);

  // --------------------------------------------------------------------------
  // EFFECT 1: Muat Seluruh Data Permanen dari IndexedDB saat Aplikasi Dibuka
  // --------------------------------------------------------------------------
  useEffect(() => {
    let active = true;
    const loadAllData = async () => {
      try {
        const [savedSchool, savedSec, savedGurus, savedStudents, savedMeetings, savedTemplates] =
          await Promise.all([
            idbGet('schoolIdentity'),
            idbGet('security'),
            idbGet('gurus'),
            idbGet('students'),
            idbGet('meetings'),
            idbGet('templates'),
          ]);
        if (!active) return;
        if (savedSchool) setSchool({ ...DEFAULT_SCHOOL_IDENTITY, ...savedSchool });
        if (savedSec) {
          setSecurityConfig(savedSec);
          if (savedSec.lockEnabled) setIsUnlocked(false);
        }
        if (Array.isArray(savedGurus)) setGurus(savedGurus);
        if (Array.isArray(savedStudents)) setStudents(savedStudents);
        if (Array.isArray(savedMeetings)) setMeetings(savedMeetings);
        if (Array.isArray(savedTemplates)) setTemplates(savedTemplates);
        setSyncStatus('Database Permanen Aktif');
      } catch (err) {
        console.error('Gagal memuat database:', err);
        setSyncStatus('Siap Digunakan');
      } finally {
        if (active) setAuthReady(true);
      }
    };
    loadAllData();
    return () => {
      active = false;
    };
  }, []);

  // Preload SheetJS untuk fitur Excel
  useEffect(() => {
    loadSheetJS();
  }, []);

  // --- Computed Maps & Active Entities ---
  const studentsMap = useMemo(() => {
    const map = {};
    students.forEach((s) => {
      map[s.id] = s;
    });
    return map;
  }, [students]);

  const gurusMap = useMemo(() => {
    const map = {};
    gurus.forEach((g) => {
      map[g.id] = g;
    });
    return map;
  }, [gurus]);

  const activeGuru = useMemo(() => {
    if (school.activeGuruId && gurusMap[school.activeGuruId]) {
      return gurusMap[school.activeGuruId];
    }
    return gurus[0] || null;
  }, [school.activeGuruId, gurus, gurusMap]);

  const activeMeeting = useMemo(() => {
    if (selectedMeetingId) {
      const found = meetings.find((m) => m.id === selectedMeetingId);
      if (found) return found;
    }
    return meetings[0] || null;
  }, [selectedMeetingId, meetings]);

  // --- Permanent Database Write Helpers ---
  const saveSchoolIdentity = async (newData) => {
    const merged = { ...school, ...newData };
    setSchool(merged);
    setSyncStatus('Menyimpan...');
    await idbSet('schoolIdentity', merged);
    setSyncStatus('Database Permanen Aktif');
    showToast('Identitas sekolah berhasil disimpan.');
  };

  const saveSecurityConfig = async (newSec) => {
    const merged = { ...securityConfig, ...newSec };
    setSecurityConfig(merged);
    await idbSet('security', merged);
    showToast('Pengaturan keamanan berhasil diperbarui.');
  };

  const saveGuru = async (guruObj) => {
    const id = guruObj.id || `guru_${Date.now()}`;
    const payload = { ...guruObj, id, updatedAt: new Date().toISOString() };
    const exists = gurus.some((g) => g.id === id);
    const next = (
      exists ? gurus.map((g) => (g.id === id ? payload : g)) : [...gurus, payload]
    ).sort((a, b) => (a.nama || '').localeCompare(b.nama || ''));
    setGurus(next);
    await idbSet('gurus', next);
    if (!school.activeGuruId) {
      const nextSchool = { ...school, activeGuruId: id };
      setSchool(nextSchool);
      await idbSet('schoolIdentity', nextSchool);
    }
    showToast('Data guru wali berhasil disimpan.');
  };

  const deleteGuru = async (id) => {
    const next = gurus.filter((g) => g.id !== id);
    setGurus(next);
    await idbSet('gurus', next);
    showToast('Data guru wali telah dihapus.');
  };

  const saveStudent = async (studentObj) => {
    const id = studentObj.id || `siswa_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
    const payload = { ...studentObj, id, updatedAt: new Date().toISOString() };
    const exists = students.some((s) => s.id === id);
    const next = (
      exists ? students.map((s) => (s.id === id ? payload : s)) : [...students, payload]
    ).sort((a, b) => (a.nama || '').localeCompare(b.nama || ''));
    setStudents(next);
    await idbSet('students', next);
    showToast('Data siswa berhasil disimpan.');
  };

  const bulkSaveStudents = async (studentList) => {
    if (!studentList.length) return;
    const prepared = studentList.map((st, i) => ({
      ...st,
      id: st.id || `siswa_${Date.now()}_${i}_${Math.random().toString(36).slice(2, 5)}`,
      updatedAt: new Date().toISOString(),
    }));
    const next = [...students, ...prepared].sort((a, b) =>
      (a.nama || '').localeCompare(b.nama || '')
    );
    setStudents(next);
    await idbSet('students', next);
    showToast(`${prepared.length} data siswa berhasil diimpor ke database.`);
  };

  const deleteStudent = async (id) => {
    const next = students.filter((s) => s.id !== id);
    setStudents(next);
    await idbSet('students', next);
    showToast('Data siswa telah dihapus.');
  };

  const saveMeeting = async (meetingObj, silent = false) => {
    const id = meetingObj.id || `meet_${Date.now()}`;
    const payload = {
      ...meetingObj,
      id,
      kodeLaporan:
        meetingObj.kodeLaporan ||
        generateKodeLaporan(
          meetingObj.tahunAjaran || school.tahunAjaranAktif,
          meetingObj.nomorPertemuan || meetings.length + 1
        ),
      updatedAt: new Date().toISOString(),
    };
    const exists = meetings.some((m) => m.id === id);
    const next = (
      exists ? meetings.map((m) => (m.id === id ? payload : m)) : [payload, ...meetings]
    ).sort((a, b) => (b.tanggal || '').localeCompare(a.tanggal || ''));
    setMeetings(next);
    await idbSet('meetings', next);
    setSelectedMeetingId(id);
    if (!silent) showToast('Data pertemuan & laporan berhasil disimpan.');
    return id;
  };

  const deleteMeeting = async (id) => {
    const next = meetings.filter((m) => m.id !== id);
    setMeetings(next);
    await idbSet('meetings', next);
    if (selectedMeetingId === id) setSelectedMeetingId('');
    showToast('Laporan pertemuan berhasil dihapus.');
  };

  const saveTemplate = async (tpl) => {
    const id = tpl.id || `tpl_${Date.now()}`;
    const payload = { ...tpl, id, updatedAt: new Date().toISOString() };
    const next = [...templates.filter((t) => t.id !== id), payload];
    setTemplates(next);
    await idbSet('templates', next);
    showToast('Template laporan berhasil disimpan.');
  };

  const deleteTemplate = async (id) => {
    const next = templates.filter((t) => t.id !== id);
    setTemplates(next);
    await idbSet('templates', next);
    showToast('Template berhasil dihapus.');
  };

  // --- Menu Navigasi (12 Modul Resmi) ---
  const NAV_ITEMS = [
    { id: 'dashboard', label: 'Dashboard', icon: LayoutDashboard },
    { id: 'identitas', label: 'Identitas Sekolah', icon: Building2 },
    { id: 'guru', label: 'Data Guru Wali', icon: UserCheck },
    { id: 'siswa', label: 'Data Siswa Binaan', icon: Users },
    { id: 'pertemuan', label: 'Pertemuan & Pembinaan', icon: CalendarDays },
    { id: 'pemantauan', label: 'Pemantauan Perkembangan', icon: ClipboardList },
    { id: 'topik', label: 'Topik & Tindak Lanjut', icon: MessageSquareText },
    { id: 'riwayat', label: 'Riwayat Laporan', icon: History },
    { id: 'rekapitulasi', label: 'Rekapitulasi', icon: BarChart3 },
    { id: 'lampiran', label: 'Lampiran & Dokumentasi', icon: Paperclip },
    { id: 'generator', label: 'Generator Laporan', icon: FileText },
    { id: 'pengaturan', label: 'Pengaturan & Backup', icon: Settings },
  ];

  // --- Loading & Lock Gate ---
  if (!authReady) {
    return (
      <div className="min-h-screen bg-[#0f2942] flex flex-col items-center justify-center text-white gap-4">
        <RefreshCw className="w-10 h-10 text-amber-400 animate-spin" />
        <p className="text-sm font-medium tracking-wide">Menghubungkan ke Database Cloud...</p>
      </div>
    );
  }

  if (securityConfig.lockEnabled && !isUnlocked) {
    return (
      <LoginPortal
        school={school}
        securityConfig={securityConfig}
        onUnlock={() => setIsUnlocked(true)}
      />
    );
  }

  // ==========================================================================
  // RENDER HALAMAN AKTIF BERDASARKAN MENU
  // ==========================================================================
  const renderPage = () => {
    switch (activeMenu) {
      case 'dashboard':
        return (
          <DashboardView
            school={school}
            activeGuru={activeGuru}
            students={students}
            meetings={meetings}
            studentsMap={studentsMap}
            onNavigate={(menu, meetingId) => {
              if (meetingId) setSelectedMeetingId(meetingId);
              setActiveMenu(menu);
            }}
          />
        );
      case 'identitas':
        return (
          <IdentitasSekolahView
            school={school}
            gurus={gurus}
            onSave={saveSchoolIdentity}
            showToast={showToast}
          />
        );
      case 'guru':
        return (
          <DataGuruView
            gurus={gurus}
            activeGuruId={school.activeGuruId}
            onSave={saveGuru}
            onDelete={(id, nama) =>
              askConfirm('Hapus Data Guru Wali', `Yakin ingin menghapus ${nama}?`, () => deleteGuru(id))
            }
            onSetActive={(id) => saveSchoolIdentity({ ...school, activeGuruId: id })}
          />
        );
      case 'siswa':
        return (
          <DataSiswaView
            students={students}
            onSave={saveStudent}
            onBulkSave={bulkSaveStudents}
            onDelete={(id, nama) =>
              askConfirm('Hapus Data Siswa', `Yakin ingin menghapus siswa "${nama}"?`, () => deleteStudent(id))
            }
            showToast={showToast}
          />
        );
      case 'pertemuan':
        return (
          <PertemuanView
            meetings={meetings}
            students={students}
            gurus={gurus}
            school={school}
            activeGuru={activeGuru}
            studentsMap={studentsMap}
            templates={templates}
            onSave={saveMeeting}
            onDelete={(id, kode) =>
              askConfirm('Hapus Pertemuan', `Hapus pertemuan kode ${kode}?`, () => deleteMeeting(id))
            }
            onOpenModule={(menu, id) => {
              setSelectedMeetingId(id);
              setActiveMenu(menu);
            }}
          />
        );
      case 'pemantauan':
        return (
          <PemantauanView
            meetings={meetings}
            activeMeeting={activeMeeting}
            onSelectMeeting={setSelectedMeetingId}
            studentsMap={studentsMap}
            onSaveMeeting={saveMeeting}
            onGoTo={(menu) => setActiveMenu(menu)}
          />
        );
      case 'topik':
        return (
          <TopikTindakLanjutView
            meetings={meetings}
            activeMeeting={activeMeeting}
            onSelectMeeting={setSelectedMeetingId}
            studentsMap={studentsMap}
            onSaveMeeting={saveMeeting}
            onGoTo={(menu) => setActiveMenu(menu)}
            showToast={showToast}
          />
        );
      case 'riwayat':
        return (
          <RiwayatLaporanView
            meetings={meetings}
            school={school}
            gurusMap={gurusMap}
            studentsMap={studentsMap}
            onEdit={(id) => {
              setSelectedMeetingId(id);
              setActiveMenu('pertemuan');
            }}
            onOpenGenerator={(id) => {
              setSelectedMeetingId(id);
              setActiveMenu('generator');
            }}
            onDuplicate={async (m) => {
              const copyObj = {
                ...m,
                id: undefined,
                kodeLaporan: undefined,
                nomorPertemuan: meetings.length + 1,
                tanggal: new Date().toISOString().slice(0, 10),
                dokumentasi: [],
              };
              await saveMeeting(copyObj);
              showToast('Format pertemuan berhasil diduplikasi sebagai pertemuan baru.');
            }}
            onDelete={(id, kode) =>
              askConfirm('Hapus Laporan', `Hapus laporan ${kode} secara permanen?`, () => deleteMeeting(id))
            }
            showToast={showToast}
          />
        );
      case 'rekapitulasi':
        return (
          <RekapitulasiView
            students={students}
            meetings={meetings}
            school={school}
            activeGuru={activeGuru}
          />
        );
      case 'lampiran':
        return (
          <LampiranDokumentasiView
            meetings={meetings}
            activeMeeting={activeMeeting}
            onSelectMeeting={setSelectedMeetingId}
            students={students}
            studentsMap={studentsMap}
            school={school}
            activeGuru={activeGuru}
            onSaveMeeting={saveMeeting}
            askConfirm={askConfirm}
            showToast={showToast}
          />
        );
      case 'generator':
        return (
          <GeneratorLaporanView
            meetings={meetings}
            activeMeeting={activeMeeting}
            onSelectMeeting={setSelectedMeetingId}
            school={school}
            gurus={gurus}
            gurusMap={gurusMap}
            studentsMap={studentsMap}
            onSaveMeeting={saveMeeting}
            onSaveTemplate={saveTemplate}
            showToast={showToast}
          />
        );
      case 'pengaturan':
        return (
          <PengaturanBackupView
            user={user}
            school={school}
            securityConfig={securityConfig}
            gurus={gurus}
            students={students}
            meetings={meetings}
            templates={templates}
            onSaveSecurity={saveSecurityConfig}
            onLockNow={() => setIsUnlocked(false)}
            onDeleteTemplate={(id, name) =>
              askConfirm('Hapus Template', `Hapus template "${name}"?`, () => deleteTemplate(id))
            }
            onRestoreBackup={async (backupData) => {
              askConfirm(
                'Pulihkan Data Backup',
                'Data yang dipulihkan akan digabungkan/menimpa data dengan ID yang sama di cloud. Lanjutkan?',
                async () => {
                  try {
                    if (backupData.school) await saveSchoolIdentity(backupData.school);
                    if (Array.isArray(backupData.gurus)) {
                      for (const g of backupData.gurus) await saveGuru(g);
                    }
                    if (Array.isArray(backupData.students)) {
                      await bulkSaveStudents(backupData.students);
                    }
                    if (Array.isArray(backupData.meetings)) {
                      for (const m of backupData.meetings) await saveMeeting(m, true);
                    }
                    showToast('Backup data berhasil dipulihkan ke cloud.');
                  } catch (err) {
                    showToast('Gagal memulihkan file backup.', 'error');
                  }
                },
                'Ya, Pulihkan'
              );
            }}
            showToast={showToast}
          />
        );
      default:
        return null;
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 flex text-slate-800 font-sans">
      {/* Mobile Sidebar Overlay */}
      {sidebarOpen && (
        <div
          className="fixed inset-0 bg-slate-900/50 z-30 lg:hidden"
          onClick={() => setSidebarOpen(false)}
        />
      )}

      {/* SIDEBAR NAVIGASI (Biru Tua + Aksen Emas) */}
      <aside
        className={`fixed lg:sticky top-0 left-0 z-40 h-screen w-64 bg-[#0f2942] text-white flex flex-col transition-transform duration-200 ease-in-out shrink-0 ${
          sidebarOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'
        }`}
      >
        <div className="p-5 border-b border-white/10 flex items-center gap-3">
          {school.logoBase64 ? (
            <img
              src={school.logoBase64}
              alt="Logo"
              className="w-10 h-10 rounded-lg bg-white p-0.5 object-contain shrink-0"
            />
          ) : (
            <div className="w-10 h-10 rounded-lg bg-amber-400/20 border border-amber-400 flex items-center justify-center text-amber-300 font-bold shrink-0">
              GW
            </div>
          )}
          <div className="min-w-0">
            <h1 className="text-sm font-bold leading-tight truncate text-white">
              GURU WALI SMA
            </h1>
            <p className="text-[11px] text-amber-300 truncate">{school.namaSekolah}</p>
          </div>
          <button
            onClick={() => setSidebarOpen(false)}
            className="lg:hidden ml-auto p-1 text-slate-300 hover:text-white"
          >
            <X className="w-5 h-5" />
          </button>
        </div>

        <nav className="flex-1 overflow-y-auto p-3 space-y-1">
          {NAV_ITEMS.map((item) => {
            const Icon = item.icon;
            const active = activeMenu === item.id;
            return (
              <button
                key={item.id}
                onClick={() => {
                  setActiveMenu(item.id);
                  setSidebarOpen(false);
                }}
                className={`w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition ${
                  active
                    ? 'bg-amber-400 text-[#0f2942] font-bold shadow-md'
                    : 'text-slate-200 hover:bg-white/10 hover:text-white'
                }`}
              >
                <Icon className={`w-4 h-4 shrink-0 ${active ? 'text-[#0f2942]' : 'text-amber-300/80'}`} />
                <span className="truncate">{item.label}</span>
              </button>
            );
          })}
        </nav>

        <div className="p-4 border-t border-white/10 bg-[#0b1f33] text-xs space-y-2">
          <div className="flex items-center justify-between text-slate-300">
            <span className="flex items-center gap-1.5">
              <span className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse" />
              {syncStatus}
            </span>
          </div>
          {securityConfig.lockEnabled && (
            <button
              onClick={() => setIsUnlocked(false)}
              className="w-full flex items-center justify-center gap-2 py-2 rounded-lg bg-white/10 hover:bg-white/20 text-amber-300 font-medium transition"
            >
              <LogOut className="w-3.5 h-3.5" /> Kunci Aplikasi
            </button>
          )}
        </div>
      </aside>

      {/* KONTEN UTAMA */}
      <div className="flex-1 flex flex-col min-w-0">
        {/* Top Bar */}
        <header className="sticky top-0 z-20 bg-white/95 backdrop-blur-sm border-b border-slate-200 px-4 sm:px-6 py-3 flex items-center justify-between gap-4">
          <div className="flex items-center gap-3 min-w-0">
            <button
              onClick={() => setSidebarOpen(true)}
              className="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100"
              aria-label="Buka Menu"
            >
              <Menu className="w-5 h-5" />
            </button>
            <div className="min-w-0">
              <h2 className="text-base sm:text-lg font-bold text-[#0f2942] truncate">
                {NAV_ITEMS.find((n) => n.id === activeMenu)?.label}
              </h2>
              <p className="text-xs text-slate-500 hidden sm:block truncate">
                {school.namaDinas} • TA {school.tahunAjaranAktif} ({school.semesterAktif})
              </p>
            </div>
          </div>

          <div className="flex items-center gap-2 sm:gap-3 shrink-0">
            <div className="hidden md:flex flex-col text-right">
              <span className="text-xs font-bold text-[#0f2942]">
                {activeGuru?.nama || 'Belum pilih Guru Wali'}
              </span>
              <span className="text-[11px] text-slate-500">
                {activeGuru ? `Kelas ${activeGuru.kelas} • Fase ${activeGuru.fase}` : 'Atur di Data Guru Wali'}
              </span>
            </div>
            <button
              onClick={() => setActiveMenu('generator')}
              className="px-3.5 py-2 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-xs sm:text-sm font-semibold flex items-center gap-2 shadow-sm transition"
            >
              <FileText className="w-4 h-4 text-amber-400" />
              <span className="hidden sm:inline">Buat Laporan</span>
            </button>
          </div>
        </header>

        {/* Main Workspace */}
        <main className="flex-1 p-4 sm:p-6 max-w-7xl w-full mx-auto">{renderPage()}</main>
      </div>

      {/* Global Toast & Confirm Modal */}
      <ToastNotification toast={toast} onClose={() => setToast(null)} />
      <ConfirmModal
        config={confirmModal}
        onCancel={() => setConfirmModal(null)}
        onConfirm={() => confirmModal?.onConfirm?.()}
      />
    </div>
  );
}

export default function App() {
  return (
    <AppErrorBoundary>
      <GuruWaliApp />
    </AppErrorBoundary>
  );
}

// ============================================================================
// MODUL 1: DASHBOARD STATISTIK
// ============================================================================
function DashboardView({ school, activeGuru, students, meetings, studentsMap, onNavigate }) {
  const monitoredStudentIds = useMemo(() => {
    const set = new Set();
    meetings.forEach((m) => (m.studentIds || []).forEach((id) => set.add(id)));
    return set;
  }, [meetings]);

  const sudahDipantau = students.filter((s) => monitoredStudentIds.has(s.id)).length;
  const belumDipantau = Math.max(0, students.length - sudahDipantau);

  // Grafik jumlah pertemuan per bulan
  const monthlyData = useMemo(() => {
    const map = {};
    meetings.forEach((m) => {
      if (!m.tanggal) return;
      const ym = m.tanggal.slice(0, 7);
      map[ym] = (map[ym] || 0) + 1;
    });
    return Object.entries(map)
      .sort(([a], [b]) => a.localeCompare(b))
      .slice(-6)
      .map(([bulan, jumlah]) => ({ bulan, jumlah }));
  }, [meetings]);

  // Grafik rekapitulasi 5 aspek pemantauan yang terisi
  const aspectData = useMemo(() => {
    return ASPEK_PEMANTAUAN.map((asp) => {
      const count = meetings.filter(
        (m) => m.pemantauan?.[asp.key]?.deskripsi?.trim()
      ).length;
      return { aspek: asp.label, jumlah: count };
    });
  }, [meetings]);

  const maxMonthly = Math.max(1, ...monthlyData.map((d) => d.jumlah));
  const maxAspect = Math.max(1, ...aspectData.map((d) => d.jumlah));
  const pctDipantau =
    students.length > 0 ? Math.round((sudahDipantau / students.length) * 100) : 0;

  return (
    <div className="space-y-6">
      {/* Banner Identitas */}
      <div className="bg-gradient-to-r from-[#0f2942] via-[#173b5e] to-[#1e4b75] rounded-2xl p-6 text-white shadow-lg border-b-4 border-amber-400">
        <div className="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <span className="inline-block px-3 py-1 rounded-full bg-amber-400/20 text-amber-300 text-xs font-semibold mb-2">
              {school.namaDinas}
            </span>
            <h1 className="text-xl sm:text-2xl font-bold">{school.namaSekolah}</h1>
            <p className="text-sm text-slate-200 mt-1">
              Tahun Ajaran Aktif: <strong>{school.tahunAjaranAktif}</strong> ({school.semesterAktif}) •
              Guru Wali: <strong>{activeGuru?.nama || 'Belum diatur'}</strong> •
              Kelas Binaan: <strong>{activeGuru?.kelas || '-'} (Fase {activeGuru?.fase || '-'})</strong>
            </p>
          </div>
          <div className="flex flex-wrap gap-2">
            <button
              onClick={() => onNavigate('pertemuan')}
              className="px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-[#0f2942] font-bold text-sm flex items-center gap-2 transition shadow-sm"
            >
              <Plus className="w-4 h-4" /> Pertemuan Baru
            </button>
            <button
              onClick={() => onNavigate('siswa')}
              className="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-sm flex items-center gap-2 transition"
            >
              <Users className="w-4 h-4 text-amber-300" /> Kelola Siswa
            </button>
          </div>
        </div>
      </div>

      {/* Stat Cards */}
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <StatCard
          title="Siswa Binaan"
          value={students.length}
          subtitle={`${sudahDipantau} sudah dipantau, ${belumDipantau} belum`}
          icon={Users}
          accent="navy"
        />
        <StatCard
          title="Total Pertemuan"
          value={meetings.length}
          subtitle={`TA ${school.tahunAjaranAktif} (${school.semesterAktif})`}
          icon={CalendarDays}
          accent="gold"
        />
        <StatCard
          title="Laporan Tersimpan"
          value={meetings.length}
          subtitle="Siap cetak PDF & Word"
          icon={FileText}
          accent="emerald"
        />
        <StatCard
          title="Cakupan Pemantauan"
          value={students.length > 0 ? `${Math.round((sudahDipantau / students.length) * 100)}%` : '0%'}
          subtitle={`${sudahDipantau} dari ${students.length} peserta didik`}
          icon={CheckCircle2}
          accent="sky"
        />
      </div>

      {/* Grafik Statistik */}
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <h3 className="text-sm font-bold text-[#0f2942] mb-4">Grafik Jumlah Pertemuan</h3>
          {monthlyData.length > 0 ? (
            <div className="h-56 flex items-end justify-around gap-2 pt-6 pb-2 border-b border-slate-200">
              {monthlyData.map((item) => {
                const heightPct = Math.max(12, Math.round((item.jumlah / maxMonthly) * 100));
                return (
                  <div key={item.bulan} className="flex flex-col items-center flex-1 h-full justify-end">
                    <span className="text-xs font-bold text-[#0f2942] mb-1">{item.jumlah}</span>
                    <div
                      className="w-full max-w-[36px] bg-[#0f2942] rounded-t-lg transition-all"
                      style={{ height: `${heightPct}%` }}
                    />
                    <span className="text-[10px] text-slate-500 mt-1.5 truncate">{item.bulan}</span>
                  </div>
                );
              })}
            </div>
          ) : (
            <div className="h-56 flex items-center justify-center text-xs text-slate-400">
              Belum ada data pertemuan untuk ditampilkan.
            </div>
          )}
        </div>

        <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <h3 className="text-sm font-bold text-[#0f2942] mb-4">Perkembangan Pemantauan Siswa</h3>
          {students.length > 0 ? (
            <div className="h-56 flex flex-col items-center justify-center gap-4">
              <div className="relative w-36 h-36">
                <svg viewBox="0 0 36 36" className="w-full h-full -rotate-90">
                  <circle
                    cx="18"
                    cy="18"
                    r="15.915"
                    fill="none"
                    stroke="#e2e8f0"
                    strokeWidth="3.8"
                  />
                  <circle
                    cx="18"
                    cy="18"
                    r="15.915"
                    fill="none"
                    stroke="#0f2942"
                    strokeWidth="3.8"
                    strokeDasharray={`${pctDipantau} ${100 - pctDipantau}`}
                    strokeLinecap="round"
                  />
                </svg>
                <div className="absolute inset-0 flex flex-col items-center justify-center">
                  <span className="text-xl font-bold text-[#0f2942]">{pctDipantau}%</span>
                  <span className="text-[10px] text-slate-500">Terpantau</span>
                </div>
              </div>
              <div className="flex items-center gap-4 text-xs">
                <span className="flex items-center gap-1.5">
                  <span className="w-2.5 h-2.5 rounded-full bg-[#0f2942]" />
                  Sudah ({sudahDipantau})
                </span>
                <span className="flex items-center gap-1.5">
                  <span className="w-2.5 h-2.5 rounded-full bg-slate-300" />
                  Belum ({belumDipantau})
                </span>
              </div>
            </div>
          ) : (
            <div className="h-56 flex items-center justify-center text-xs text-slate-400">
              Tambahkan data siswa binaan terlebih dahulu.
            </div>
          )}
        </div>

        <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <h3 className="text-sm font-bold text-[#0f2942] mb-4">Rekapitulasi Kategori Pemantauan</h3>
          <div className="h-56 flex flex-col justify-center space-y-3">
            {aspectData.map((item) => {
              const widthPct = Math.round((item.jumlah / maxAspect) * 100);
              return (
                <div key={item.aspek} className="space-y-1">
                  <div className="flex justify-between text-xs">
                    <span className="font-medium text-slate-700">{item.aspek}</span>
                    <span className="font-bold text-[#0f2942]">{item.jumlah}</span>
                  </div>
                  <div className="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div
                      className="h-full bg-amber-500 rounded-full transition-all"
                      style={{ width: `${widthPct}%` }}
                    />
                  </div>
                </div>
              );
            })}
          </div>
        </div>
      </div>

      {/* Riwayat Laporan Terbaru */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs">
        <div className="flex items-center justify-between mb-4">
          <h3 className="text-sm font-bold text-[#0f2942]">Riwayat Laporan Pembinaan Terbaru</h3>
          <button
            onClick={() => onNavigate('riwayat')}
            className="text-xs font-semibold text-amber-600 hover:underline"
          >
            Lihat Semua →
          </button>
        </div>
        {meetings.length === 0 ? (
          <p className="text-sm text-slate-500 text-center py-8">
            Belum ada catatan pertemuan. Klik tombol <strong>Pertemuan Baru</strong> untuk mulai mendokumentasikan pembinaan.
          </p>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-sm text-left">
              <thead>
                <tr className="border-b border-slate-200 text-xs text-slate-500 uppercase">
                  <th className="py-2.5 px-3">Kode</th>
                  <th className="py-2.5 px-3">Tanggal</th>
                  <th className="py-2.5 px-3">Siswa Binaan</th>
                  <th className="py-2.5 px-3">Topik</th>
                  <th className="py-2.5 px-3">Jenis</th>
                  <th className="py-2.5 px-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {meetings.slice(0, 5).map((m) => {
                  const names = (m.studentIds || []).map((id) => studentsMap[id]?.nama).filter(Boolean);
                  return (
                    <tr key={m.id} className="hover:bg-slate-50">
                      <td className="py-2.5 px-3 font-mono text-xs font-semibold text-[#0f2942]">
                        {m.kodeLaporan}
                      </td>
                      <td className="py-2.5 px-3 whitespace-nowrap">{formatTanggalID(m.tanggal)}</td>
                      <td className="py-2.5 px-3 max-w-xs truncate">
                        {names.length > 0 ? names.join(', ') : '-'}
                      </td>
                      <td className="py-2.5 px-3 max-w-xs truncate">{m.topikUtama || '-'}</td>
                      <td className="py-2.5 px-3">
                        <span className="px-2 py-0.5 rounded-full text-xs font-medium bg-blue-50 text-[#0f2942]">
                          {m.jenisPertemuan || 'Individu'}
                        </span>
                      </td>
                      <td className="py-2.5 px-3 text-right">
                        <button
                          onClick={() => onNavigate('generator', m.id)}
                          className="text-xs font-semibold text-[#0f2942] hover:text-amber-600"
                        >
                          Buka Laporan
                        </button>
                      </td>
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 2: IDENTITAS SEKOLAH DAN PENGATURAN LAPORAN
// ============================================================================
function IdentitasSekolahView({ school, gurus, onSave, showToast }) {
  const [form, setForm] = useState(school);
  const [newYear, setNewYear] = useState('');

  useEffect(() => {
    setForm(school);
  }, [school]);

  const handleLogoUpload = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    try {
      const base64 = await compressImageToBase64(file, 260, 0.85);
      setForm((prev) => ({ ...prev, logoBase64: base64 }));
      showToast('Logo berhasil dimuat. Klik Simpan Identitas untuk menyimpan.');
    } catch (err) {
      showToast('Gagal mengunggah logo.', 'error');
    }
  };

  const handleAddYear = () => {
    const trimmed = newYear.trim();
    if (!trimmed) return;
    if (!form.daftarTahunAjaran.includes(trimmed)) {
      setForm((prev) => ({
        ...prev,
        daftarTahunAjaran: [...prev.daftarTahunAjaran, trimmed],
        tahunAjaranAktif: trimmed,
      }));
      setNewYear('');
    }
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    onSave(form);
  };

  return (
    <form onSubmit={handleSubmit} className="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
        <div>
          <h3 className="text-base font-bold text-[#0f2942]">Pengaturan Identitas Sekolah & Periode</h3>
          <p className="text-xs text-slate-500">
            Data ini secara otomatis muncul pada Halaman Cover, Header, dan seluruh halaman laporan resmi.
          </p>
        </div>
        <button
          type="submit"
          className="px-5 py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-sm font-semibold flex items-center gap-2 shadow-sm transition self-start"
        >
          <Save className="w-4 h-4 text-amber-400" /> Simpan Identitas
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
        {/* Logo Sekolah */}
        <div className="md:col-span-2 flex flex-col sm:flex-row items-center gap-5 p-4 rounded-xl bg-slate-50 border border-slate-200">
          <div className="w-24 h-24 rounded-2xl bg-white border border-slate-300 flex items-center justify-center overflow-hidden shrink-0">
            {form.logoBase64 ? (
              <img src={form.logoBase64} alt="Logo Sekolah" className="w-full h-full object-contain p-1" />
            ) : (
              <Building2 className="w-10 h-10 text-slate-300" />
            )}
          </div>
          <div className="space-y-2 text-center sm:text-left">
            <h4 className="text-sm font-bold text-slate-800">Logo Resmi Sekolah</h4>
            <p className="text-xs text-slate-500">Format PNG atau JPG. Otomatis dioptimalkan untuk dokumen A4.</p>
            <div className="flex flex-wrap justify-center sm:justify-start gap-2">
              <label className="px-3.5 py-2 rounded-lg bg-[#0f2942] text-white text-xs font-semibold cursor-pointer hover:bg-[#173b5e] flex items-center gap-1.5">
                <Upload className="w-3.5 h-3.5 text-amber-400" /> Unggah Logo
                <input type="file" accept="image/png,image/jpeg" onChange={handleLogoUpload} className="hidden" />
              </label>
              {form.logoBase64 && (
                <button
                  type="button"
                  onClick={() => setForm((p) => ({ ...p, logoBase64: '' }))}
                  className="px-3 py-2 rounded-lg bg-red-50 text-red-600 text-xs font-semibold hover:bg-red-100"
                >
                  Hapus Logo
                </button>
              )}
            </div>
          </div>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Nama Sekolah *</label>
          <input
            type="text"
            required
            value={form.namaSekolah}
            onChange={(e) => setForm({ ...form, namaSekolah: e.target.value })}
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:border-[#0f2942] outline-none"
          />
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Nama Dinas Pendidikan</label>
          <input
            type="text"
            value={form.namaDinas}
            onChange={(e) => setForm({ ...form, namaDinas: e.target.value })}
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:border-[#0f2942] outline-none"
          />
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Tahun Ajaran Aktif</label>
          <div className="flex gap-2">
            <select
              value={form.tahunAjaranAktif}
              onChange={(e) => setForm({ ...form, tahunAjaranAktif: e.target.value })}
              className="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              {(form.daftarTahunAjaran || []).map((yr) => (
                <option key={yr} value={yr}>{yr}</option>
              ))}
            </select>
            <input
              type="text"
              placeholder="Tambah (mis. 2028/2029)"
              value={newYear}
              onChange={(e) => setNewYear(e.target.value)}
              className="w-40 px-3 py-2 rounded-xl border border-slate-300 text-xs"
            />
            <button
              type="button"
              onClick={handleAddYear}
              className="px-3 py-2 rounded-xl bg-amber-400 text-[#0f2942] text-xs font-bold hover:bg-amber-300"
            >
              +
            </button>
          </div>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Semester Aktif</label>
          <select
            value={form.semesterAktif}
            onChange={(e) => setForm({ ...form, semesterAktif: e.target.value })}
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="Ganjil">Ganjil</option>
            <option value="Genap">Genap</option>
          </select>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Guru Wali Aktif</label>
          <select
            value={form.activeGuruId || ''}
            onChange={(e) => setForm({ ...form, activeGuruId: e.target.value })}
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="">-- Pilih Guru Wali --</option>
            {gurus.map((g) => (
              <option key={g.id} value={g.id}>
                {g.nama} ({g.kelas} - Fase {g.fase})
              </option>
            ))}
          </select>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Kota / Kabupaten (untuk Tanda Tangan)</label>
          <input
            type="text"
            value={form.kotaKabupaten || ''}
            onChange={(e) => setForm({ ...form, kotaKabupaten: e.target.value })}
            placeholder="Bandar Lampung"
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Nama Kepala Sekolah (Opsional)</label>
          <input
            type="text"
            value={form.namaKepalaSekolah || ''}
            onChange={(e) => setForm({ ...form, namaKepalaSekolah: e.target.value })}
            placeholder="Drs. H. Nama Kepala Sekolah, M.Pd."
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">NIP Kepala Sekolah (Opsional)</label>
          <input
            type="text"
            value={form.nipKepalaSekolah || ''}
            onChange={(e) => setForm({ ...form, nipKepalaSekolah: e.target.value })}
            placeholder="197001011995011001"
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>

        <div className="md:col-span-2">
          <label className="block text-xs font-semibold text-slate-700 mb-1">Periode Laporan</label>
          <input
            type="text"
            value={form.periodeLaporan || ''}
            onChange={(e) => setForm({ ...form, periodeLaporan: e.target.value })}
            placeholder="Contoh: Semester Ganjil Tahun Pelajaran 2026/2027"
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>
      </div>
    </form>
  );
}

// ============================================================================
// MODUL 3: DATA GURU WALI
// ============================================================================
function DataGuruView({ gurus, activeGuruId, onSave, onDelete, onSetActive }) {
  const empty = { nama: '', nip: '', kelas: '', fase: 'E', catatan: '' };
  const [form, setForm] = useState(empty);
  const [editing, setEditing] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!form.nama.trim()) return;
    await onSave(form);
    setForm(empty);
    setEditing(false);
  };

  return (
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <form
        onSubmit={handleSubmit}
        className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4 h-fit"
      >
        <h3 className="text-sm font-bold text-[#0f2942] border-b border-slate-100 pb-3">
          {editing ? 'Edit Data Guru Wali' : 'Tambah Guru Wali Baru'}
        </h3>
        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap & Gelar *</label>
          <input
            type="text"
            required
            value={form.nama}
            onChange={(e) => setForm({ ...form, nama: e.target.value })}
            placeholder="Contoh: Budi Santoso, S.Pd., M.Pd."
            className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>
        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">NIP (Opsional)</label>
          <input
            type="text"
            value={form.nip}
            onChange={(e) => setForm({ ...form, nip: e.target.value })}
            placeholder="198505122010011005"
            className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>
        <div className="grid grid-cols-2 gap-3">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Kelas Binaan *</label>
            <input
              type="text"
              required
              value={form.kelas}
              onChange={(e) => setForm({ ...form, kelas: e.target.value })}
              placeholder="Mis. X-1 / XI-IPA 2"
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Fase Pembelajaran</label>
            <select
              value={form.fase}
              onChange={(e) => setForm({ ...form, fase: e.target.value })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              <option value="E">Fase E (Kelas X)</option>
              <option value="F">Fase F (Kelas XI/XII)</option>
            </select>
          </div>
        </div>
        <div className="flex gap-2 pt-2">
          <button
            type="submit"
            className="flex-1 py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-sm font-semibold"
          >
            {editing ? 'Perbarui Data' : 'Simpan Guru Wali'}
          </button>
          {editing && (
            <button
              type="button"
              onClick={() => {
                setForm(empty);
                setEditing(false);
              }}
              className="px-3 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm"
            >
              Batal
            </button>
          )}
        </div>
      </form>

      <div className="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 shadow-xs">
        <h3 className="text-sm font-bold text-[#0f2942] mb-4">Daftar Guru Wali Terdaftar ({gurus.length})</h3>
        {gurus.length === 0 ? (
          <p className="text-sm text-slate-500 text-center py-10">
            Belum ada data Guru Wali. Silakan tambahkan melalui formulir di samping.
          </p>
        ) : (
          <div className="space-y-3">
            {gurus.map((g) => {
              const isActive = activeGuruId === g.id;
              return (
                <div
                  key={g.id}
                  className={`p-4 rounded-xl border flex flex-col sm:flex-row sm:items-center justify-between gap-3 ${
                    isActive ? 'border-amber-400 bg-amber-50/40' : 'border-slate-200'
                  }`}
                >
                  <div>
                    <div className="flex items-center gap-2">
                      <span className="font-bold text-[#0f2942] text-sm">{g.nama}</span>
                      {isActive && (
                        <span className="px-2 py-0.5 rounded-full bg-amber-400 text-[#0f2942] text-[10px] font-bold">
                          AKTIF
                        </span>
                      )}
                    </div>
                    <p className="text-xs text-slate-600 mt-0.5">
                      NIP: {g.nip || '-'} • Kelas Binaan: <strong>{g.kelas}</strong> • Fase <strong>{g.fase}</strong>
                    </p>
                  </div>
                  <div className="flex items-center gap-2">
                    {!isActive && (
                      <button
                        onClick={() => onSetActive(g.id)}
                        className="px-3 py-1.5 rounded-lg bg-emerald-50 text-emerald-700 hover:bg-emerald-100 text-xs font-semibold"
                      >
                        Jadikan Aktif
                      </button>
                    )}
                    <button
                      onClick={() => {
                        setForm(g);
                        setEditing(true);
                      }}
                      className="p-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700"
                      title="Edit"
                    >
                      <Edit className="w-4 h-4" />
                    </button>
                    <button
                      onClick={() => onDelete(g.id, g.nama)}
                      className="p-2 rounded-lg bg-red-50 hover:bg-red-100 text-red-600"
                      title="Hapus"
                    >
                      <Trash2 className="w-4 h-4" />
                    </button>
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 4: MANAJEMEN DATA SISWA BINAAN (MANUAL + IMPOR/EKSPOR EXCEL & CSV)
// ============================================================================
function DataSiswaView({ students, onSave, onBulkSave, onDelete, showToast }) {
  const emptyStudent = {
    nis: '',
    nama: '',
    jenisKelamin: 'L',
    kelas: '',
    fase: 'E',
    keterangan: '',
  };
  const [form, setForm] = useState(emptyStudent);
  const [showForm, setShowForm] = useState(false);
  const [search, setSearch] = useState('');
  const [filterKelas, setFilterKelas] = useState('');
  const [filterFase, setFilterFase] = useState('');
  const [importPreview, setImportPreview] = useState(null);
  const fileInputRef = useRef(null);

  const uniqueClasses = useMemo(
    () => [...new Set(students.map((s) => s.kelas).filter(Boolean))].sort(),
    [students]
  );

  const filteredStudents = useMemo(() => {
    return students.filter((s) => {
      const q = search.toLowerCase();
      const matchSearch =
        !q ||
        (s.nama || '').toLowerCase().includes(q) ||
        (s.nis || '').toLowerCase().includes(q);
      const matchKelas = !filterKelas || s.kelas === filterKelas;
      const matchFase = !filterFase || s.fase === filterFase;
      return matchSearch && matchKelas && matchFase;
    });
  }, [students, search, filterKelas, filterFase]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!form.nama.trim()) return;
    // Cek duplikasi NIS saat tambah baru
    if (!form.id && form.nis.trim()) {
      const dup = students.find(
        (s) => s.nis && s.nis.trim().toLowerCase() === form.nis.trim().toLowerCase()
      );
      if (dup) {
        showToast(`NIS/NISN ${form.nis} sudah terdaftar atas nama ${dup.nama}.`, 'error');
        return;
      }
    }
    await onSave(form);
    setForm(emptyStudent);
    setShowForm(false);
  };

  // Unduh Template Excel (.xlsx) atau fallback CSV
  const handleDownloadTemplate = async () => {
    const rows = [
      ['No', 'NIS/NISN', 'Nama Lengkap Siswa', 'Jenis Kelamin', 'Kelas', 'Fase', 'Keterangan Tambahan'],
      [1, '0091234567', 'Ahmad Fauzan', 'L', 'X-1', 'E', 'Ketua Kelas'],
      [2, '0091234568', 'Siti Aisyah Putri', 'P', 'X-1', 'E', 'Aktif di KIR'],
    ];
    const XLSX = await loadSheetJS();
    if (XLSX) {
      const ws = XLSX.utils.aoa_to_sheet(rows);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, 'Template Siswa');
      XLSX.writeFile(wb, 'Template_Daftar_Siswa_Guru_Wali.xlsx');
    } else {
      const csv = rows.map((r) => r.join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'Template_Daftar_Siswa_Guru_Wali.csv';
      a.click();
      URL.revokeObjectURL(url);
    }
    showToast('Template daftar siswa berhasil diunduh.');
  };

  // Ekspor Data Siswa ke Excel
  const handleExportExcel = async () => {
    if (students.length === 0) {
      showToast('Belum ada data siswa untuk diekspor.', 'error');
      return;
    }
    const rows = [
      ['No', 'NIS/NISN', 'Nama Lengkap Siswa', 'Jenis Kelamin', 'Kelas', 'Fase', 'Keterangan Tambahan'],
      ...students.map((s, idx) => [
        idx + 1,
        s.nis || '',
        s.nama || '',
        s.jenisKelamin || 'L',
        s.kelas || '',
        s.fase || 'E',
        s.keterangan || '',
      ]),
    ];
    const XLSX = await loadSheetJS();
    if (XLSX) {
      const ws = XLSX.utils.aoa_to_sheet(rows);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, 'Siswa Binaan');
      XLSX.writeFile(wb, 'Data_Siswa_Binaan.xlsx');
    } else {
      const csv = rows.map((r) => r.map((c) => `"${String(c).replace(/"/g, '""')}"`).join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'Data_Siswa_Binaan.csv';
      a.click();
      URL.revokeObjectURL(url);
    }
    showToast('Data siswa berhasil diekspor.');
  };

  // Impor Excel (.xlsx) & CSV dengan Validasi Kolom & Cek Duplikasi
  const handleFileImport = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    try {
      let rawRows = [];
      const isCSV = file.name.toLowerCase().endsWith('.csv');
      if (isCSV) {
        const text = await file.text();
        rawRows = parseCSVText(text);
      } else {
        const XLSX = await loadSheetJS();
        if (!XLSX) {
          showToast('Library Excel belum siap. Gunakan format .csv atau muat ulang halaman.', 'error');
          return;
        }
        const buf = await file.arrayBuffer();
        const wb = XLSX.read(buf, { type: 'array' });
        const ws = wb.Sheets[wb.SheetNames[0]];
        rawRows = XLSX.utils.sheet_to_json(ws, { header: 1 });
      }

      if (rawRows.length < 2) {
        showToast('File kosong atau tidak memiliki baris data.', 'error');
        return;
      }

      const header = rawRows[0].map((h) => String(h || '').toLowerCase().trim());
      const findCol = (keywords) =>
        header.findIndex((h) => keywords.some((k) => h.includes(k)));

      const idxNis = findCol(['nis', 'nisn']);
      const idxNama = findCol(['nama']);
      const idxJK = findCol(['kelamin', 'jk', 'l/p', 'gender']);
      const idxKelas = findCol(['kelas']);
      const idxFase = findCol(['fase']);
      const idxKet = findCol(['ket', 'catatan']);

      if (idxNama === -1) {
        showToast('Kolom "Nama" tidak ditemukan. Pastikan menggunakan format template.', 'error');
        return;
      }

      const existingNisSet = new Set(
        students.map((s) => (s.nis || '').trim().toLowerCase()).filter(Boolean)
      );

      const parsed = [];
      let skippedDuplicates = 0;

      for (let i = 1; i < rawRows.length; i++) {
        const row = rawRows[i];
        if (!row || !row[idxNama] || !String(row[idxNama]).trim()) continue;
        const nis = idxNis !== -1 ? String(row[idxNis] || '').trim() : '';
        if (nis && existingNisSet.has(nis.toLowerCase())) {
          skippedDuplicates++;
          continue;
        }
        if (nis) existingNisSet.add(nis.toLowerCase());

        const rawJK = idxJK !== -1 ? String(row[idxJK] || 'L').trim().toUpperCase() : 'L';
        const jk = rawJK.startsWith('P') ? 'P' : 'L';
        const rawFase = idxFase !== -1 ? String(row[idxFase] || 'E').trim().toUpperCase() : 'E';
        const fase = rawFase.includes('F') ? 'F' : 'E';

        parsed.push({
          nis,
          nama: String(row[idxNama]).trim(),
          jenisKelamin: jk,
          kelas: idxKelas !== -1 ? String(row[idxKelas] || '').trim() : '',
          fase,
          keterangan: idxKet !== -1 ? String(row[idxKet] || '').trim() : '',
        });
      }

      setImportPreview({ rows: parsed, skippedDuplicates, fileName: file.name });
    } catch (err) {
      console.error(err);
      showToast('Gagal membaca file Excel/CSV. Pastikan format benar.', 'error');
    } finally {
      if (fileInputRef.current) fileInputRef.current.value = '';
    }
  };

  return (
    <div className="space-y-5">
      {/* Toolbar */}
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-wrap items-center justify-between gap-3">
        <div className="flex flex-wrap items-center gap-2">
          <button
            onClick={() => {
              setForm(emptyStudent);
              setShowForm(true);
            }}
            className="px-4 py-2 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5"
          >
            <Plus className="w-4 h-4 text-amber-400" /> Tambah Siswa
          </button>

          <label className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 cursor-pointer">
            <Upload className="w-4 h-4" /> Impor Excel / CSV
            <input
              ref={fileInputRef}
              type="file"
              accept=".xlsx,.xls,.csv"
              onChange={handleFileImport}
              className="hidden"
            />
          </label>

          <button
            onClick={handleDownloadTemplate}
            className="px-3.5 py-2 rounded-xl bg-amber-50 border border-amber-300 text-amber-800 hover:bg-amber-100 text-xs sm:text-sm font-semibold flex items-center gap-1.5"
          >
            <FileSpreadsheet className="w-4 h-4" /> Unduh Template
          </button>

          <button
            onClick={handleExportExcel}
            className="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold flex items-center gap-1.5"
          >
            <Download className="w-4 h-4" /> Ekspor Excel
          </button>
        </div>

        <div className="text-xs font-semibold text-slate-500">
          Total: <span className="text-[#0f2942]">{students.length}</span> Siswa Binaan
        </div>
      </div>

      {/* Preview Validasi Impor */}
      {importPreview && (
        <div className="bg-emerald-50 border border-emerald-300 rounded-2xl p-5 space-y-3">
          <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <h4 className="text-sm font-bold text-emerald-900">
                Validasi Impor: {importPreview.fileName}
              </h4>
              <p className="text-xs text-emerald-800">
                Ditemukan <strong>{importPreview.rows.length}</strong> siswa valid siap disimpan
                {importPreview.skippedDuplicates > 0 &&
                  ` (${importPreview.skippedDuplicates} data duplikat NIS dilewati)`}.
              </p>
            </div>
            <div className="flex gap-2">
              <button
                onClick={() => setImportPreview(null)}
                className="px-3 py-1.5 rounded-lg bg-white border border-slate-300 text-xs font-semibold text-slate-700"
              >
                Batal
              </button>
              <button
                disabled={importPreview.rows.length === 0}
                onClick={async () => {
                  await onBulkSave(importPreview.rows);
                  setImportPreview(null);
                }}
                className="px-4 py-1.5 rounded-lg bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold disabled:opacity-50"
              >
                Simpan {importPreview.rows.length} Siswa ke Database
              </button>
            </div>
          </div>
          {importPreview.rows.length > 0 && (
            <div className="max-h-48 overflow-y-auto bg-white rounded-xl border border-emerald-200">
              <table className="w-full text-xs text-left">
                <thead className="bg-emerald-100/70">
                  <tr>
                    <th className="p-2">NIS/NISN</th>
                    <th className="p-2">Nama</th>
                    <th className="p-2">L/P</th>
                    <th className="p-2">Kelas</th>
                    <th className="p-2">Fase</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-100">
                  {importPreview.rows.slice(0, 10).map((r, i) => (
                    <tr key={i}>
                      <td className="p-2">{r.nis || '-'}</td>
                      <td className="p-2 font-medium">{r.nama}</td>
                      <td className="p-2">{r.jenisKelamin}</td>
                      <td className="p-2">{r.kelas}</td>
                      <td className="p-2">{r.fase}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          )}
        </div>
      )}

      {/* Modal / Panel Form Tambah & Edit Siswa */}
      {showForm && (
        <form
          onSubmit={handleSubmit}
          className="bg-white rounded-2xl border-2 border-[#0f2942]/20 p-5 shadow-md space-y-4"
        >
          <div className="flex items-center justify-between">
            <h3 className="text-sm font-bold text-[#0f2942]">
              {form.id ? 'Edit Data Siswa' : 'Tambah Siswa Binaan Baru'}
            </h3>
            <button type="button" onClick={() => setShowForm(false)} className="text-slate-400 hover:text-slate-600">
              <X className="w-5 h-5" />
            </button>
          </div>
          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">NIS / NISN</label>
              <input
                type="text"
                value={form.nis}
                onChange={(e) => setForm({ ...form, nis: e.target.value })}
                placeholder="0091234567"
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap Siswa *</label>
              <input
                type="text"
                required
                value={form.nama}
                onChange={(e) => setForm({ ...form, nama: e.target.value })}
                placeholder="Nama lengkap peserta didik"
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">Jenis Kelamin</label>
              <select
                value={form.jenisKelamin}
                onChange={(e) => setForm({ ...form, jenisKelamin: e.target.value })}
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
              >
                <option value="L">Laki-laki (L)</option>
                <option value="P">Perempuan (P)</option>
              </select>
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">Kelas *</label>
              <input
                type="text"
                required
                value={form.kelas}
                onChange={(e) => setForm({ ...form, kelas: e.target.value })}
                placeholder="Contoh: X-1 / XI-2"
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">Fase</label>
              <select
                value={form.fase}
                onChange={(e) => setForm({ ...form, fase: e.target.value })}
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
              >
                <option value="E">Fase E</option>
                <option value="F">Fase F</option>
              </select>
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 mb-1">Keterangan Tambahan</label>
              <input
                type="text"
                value={form.keterangan}
                onChange={(e) => setForm({ ...form, keterangan: e.target.value })}
                placeholder="Opsional"
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          </div>
          <div className="flex justify-end gap-2">
            <button
              type="button"
              onClick={() => setShowForm(false)}
              className="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium"
            >
              Batal
            </button>
            <button
              type="submit"
              className="px-5 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold"
            >
              Simpan Data Siswa
            </button>
          </div>
        </form>
      )}

      {/* Filter & Pencarian */}
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs space-y-4">
        <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div className="relative">
            <Search className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
            <input
              type="text"
              placeholder="Cari nama atau NIS/NISN..."
              value={search}
              onChange={(e) => setSearch(e.target.value)}
              className="w-full pl-9 pr-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <select
            value={filterKelas}
            onChange={(e) => setFilterKelas(e.target.value)}
            className="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="">Semua Kelas</option>
            {uniqueClasses.map((k) => (
              <option key={k} value={k}>Kelas {k}</option>
            ))}
          </select>
          <select
            value={filterFase}
            onChange={(e) => setFilterFase(e.target.value)}
            className="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="">Semua Fase</option>
            <option value="E">Fase E</option>
            <option value="F">Fase F</option>
          </select>
        </div>

        {/* Tabel Siswa */}
        <div className="overflow-x-auto">
          <table className="w-full text-sm text-left">
            <thead>
              <tr className="bg-slate-50 border-y border-slate-200 text-xs text-slate-600 uppercase">
                <th className="py-2.5 px-3 w-12">No</th>
                <th className="py-2.5 px-3">NIS / NISN</th>
                <th className="py-2.5 px-3">Nama Lengkap</th>
                <th className="py-2.5 px-3">L/P</th>
                <th className="py-2.5 px-3">Kelas</th>
                <th className="py-2.5 px-3">Fase</th>
                <th className="py-2.5 px-3">Keterangan</th>
                <th className="py-2.5 px-3 text-right">Aksi</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {filteredStudents.length === 0 ? (
                <tr>
                  <td colSpan={8} className="py-10 text-center text-slate-400">
                    Tidak ada data siswa yang cocok. Tambahkan manual atau impor dari file Excel/CSV.
                  </td>
                </tr>
              ) : (
                filteredStudents.map((s, idx) => (
                  <tr key={s.id} className="hover:bg-slate-50">
                    <td className="py-2.5 px-3 text-slate-500">{idx + 1}</td>
                    <td className="py-2.5 px-3 font-mono text-xs">{s.nis || '-'}</td>
                    <td className="py-2.5 px-3 font-semibold text-[#0f2942]">{s.nama}</td>
                    <td className="py-2.5 px-3">{s.jenisKelamin}</td>
                    <td className="py-2.5 px-3">{s.kelas}</td>
                    <td className="py-2.5 px-3">
                      <span className="px-2 py-0.5 rounded-full text-xs font-semibold bg-amber-100 text-amber-800">
                        Fase {s.fase}
                      </span>
                    </td>
                    <td className="py-2.5 px-3 text-slate-600 max-w-xs truncate">{s.keterangan || '-'}</td>
                    <td className="py-2.5 px-3 text-right whitespace-nowrap space-x-1">
                      <button
                        onClick={() => {
                          setForm(s);
                          setShowForm(true);
                        }}
                        className="p-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700"
                        title="Edit"
                      >
                        <Edit className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => onDelete(s.id, s.nama)}
                        className="p-1.5 rounded-lg bg-red-50 hover:bg-red-100 text-red-600"
                        title="Hapus"
                      >
                        <Trash2 className="w-3.5 h-3.5" />
                      </button>
                    </td>
                  </tr>
                ))
              )}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 5: MANAJEMEN PERTEMUAN DAN PEMBINAAN
// ============================================================================
function PertemuanView({
  meetings,
  students,
  gurus,
  school,
  activeGuru,
  studentsMap,
  templates,
  onSave,
  onDelete,
  onOpenModule,
}) {
  const createDefaultForm = () => ({
    nomorPertemuan: meetings.length + 1,
    tanggal: new Date().toISOString().slice(0, 10),
    semester: school.semesterAktif,
    tahunAjaran: school.tahunAjaranAktif,
    guruId: activeGuru?.id || '',
    namaGuruWali: activeGuru?.nama || '',
    kelas: activeGuru?.kelas || '',
    fase: activeGuru?.fase || 'E',
    jenisPertemuan: 'Individu',
    tempat: 'Ruang Guru Wali / Kelas',
    topikUtama: '',
    studentIds: [],
    pemantauan: createEmptyPemantauan(),
    topikDetail: createEmptyTopik(),
    deskripsiOtomatis: createEmptyDeskripsiOtomatis(),
    daftarHadir: [],
    dokumentasi: [],
  });

  const [form, setForm] = useState(createDefaultForm);
  const [studentSearch, setStudentSearch] = useState('');

  const filteredStudents = useMemo(() => {
    const q = studentSearch.toLowerCase();
    return students.filter(
      (s) =>
        !q ||
        s.nama.toLowerCase().includes(q) ||
        (s.kelas || '').toLowerCase().includes(q)
    );
  }, [students, studentSearch]);

  const toggleStudent = (id) => {
    setForm((prev) => {
      const exists = prev.studentIds.includes(id);
      const nextIds = exists
        ? prev.studentIds.filter((x) => x !== id)
        : prev.jenisPertemuan === 'Individu'
        ? [id]
        : [...prev.studentIds, id];
      return { ...prev, studentIds: nextIds };
    });
  };

  const applyTemplate = (tplId) => {
    const tpl = templates.find((t) => t.id === tplId);
    if (!tpl) return;
    setForm((prev) => ({
      ...prev,
      topikUtama: tpl.topikUtama || prev.topikUtama,
      tempat: tpl.tempat || prev.tempat,
      pemantauan: tpl.pemantauan ? JSON.parse(JSON.stringify(tpl.pemantauan)) : prev.pemantauan,
      topikDetail: tpl.topikDetail ? JSON.parse(JSON.stringify(tpl.topikDetail)) : prev.topikDetail,
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    const chosenGuru = gurus.find((g) => g.id === form.guruId);
    // Sinkronkan daftar hadir otomatis dengan siswa yang dipilih jika daftar hadir kosong
    let daftarHadir = form.daftarHadir || [];
    if (daftarHadir.length === 0 && form.studentIds.length > 0) {
      daftarHadir = form.studentIds.map((sid) => ({
        studentId: sid,
        nama: studentsMap[sid]?.nama || '-',
        kelas: studentsMap[sid]?.kelas || form.kelas,
        status: 'Hadir',
        keterangan: '',
      }));
    }
    const savedId = await onSave({
      ...form,
      namaGuruWali: chosenGuru?.nama || form.namaGuruWali,
      daftarHadir,
    });
    if (savedId) {
      setForm(createDefaultForm());
    }
  };

  return (
    <div className="space-y-6">
      <form onSubmit={handleSubmit} className="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div>
            <h3 className="text-base font-bold text-[#0f2942]">
              {form.id ? `Edit Pertemuan (${form.kodeLaporan})` : 'Buat Catatan Pertemuan Pembinaan Baru'}
            </h3>
            <p className="text-xs text-slate-500">
              Pilih satu siswa (Individu) atau beberapa siswa (Kelompok) dari database siswa binaan.
            </p>
          </div>
          {templates.length > 0 && (
            <select
              defaultValue=""
              onChange={(e) => applyTemplate(e.target.value)}
              className="px-3 py-2 rounded-xl border border-amber-300 bg-amber-50 text-xs font-semibold text-amber-900"
            >
              <option value="">Terapkan Template Laporan...</option>
              {templates.map((t) => (
                <option key={t.id} value={t.id}>{t.namaTemplate}</option>
              ))}
            </select>
          )}
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Nomor Pertemuan</label>
            <input
              type="number"
              min="1"
              required
              value={form.nomorPertemuan}
              onChange={(e) => setForm({ ...form, nomorPertemuan: Number(e.target.value) })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Tanggal Pertemuan *</label>
            <input
              type="date"
              required
              value={form.tanggal}
              onChange={(e) => setForm({ ...form, tanggal: e.target.value })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Tahun Ajaran</label>
            <select
              value={form.tahunAjaran}
              onChange={(e) => setForm({ ...form, tahunAjaran: e.target.value })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              {(school.daftarTahunAjaran || [school.tahunAjaranAktif]).map((y) => (
                <option key={y} value={y}>{y}</option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Semester</label>
            <select
              value={form.semester}
              onChange={(e) => setForm({ ...form, semester: e.target.value })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              <option value="Ganjil">Ganjil</option>
              <option value="Genap">Genap</option>
            </select>
          </div>

          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Guru Wali</label>
            <select
              value={form.guruId}
              onChange={(e) => {
                const g = gurus.find((x) => x.id === e.target.value);
                setForm({
                  ...form,
                  guruId: e.target.value,
                  namaGuruWali: g?.nama || '',
                  kelas: g?.kelas || form.kelas,
                  fase: g?.fase || form.fase,
                });
              }}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              <option value="">-- Pilih Guru Wali --</option>
              {gurus.map((g) => (
                <option key={g.id} value={g.id}>{g.nama}</option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Kelas</label>
            <input
              type="text"
              value={form.kelas}
              onChange={(e) => setForm({ ...form, kelas: e.target.value })}
              placeholder="Contoh: X-1"
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Jenis Pertemuan</label>
            <select
              value={form.jenisPertemuan}
              onChange={(e) => setForm({ ...form, jenisPertemuan: e.target.value })}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
            >
              <option value="Individu">Individu (1 Siswa)</option>
              <option value="Kelompok">Kelompok (Beberapa Siswa)</option>
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Tempat Pelaksanaan</label>
            <input
              type="text"
              value={form.tempat}
              onChange={(e) => setForm({ ...form, tempat: e.target.value })}
              placeholder="Ruang BK / Kelas / Perpustakaan"
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
            />
          </div>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">Topik Utama yang Dibahas *</label>
          <input
            type="text"
            required
            value={form.topikUtama}
            onChange={(e) => setForm({ ...form, topikUtama: e.target.value })}
            placeholder="Contoh: Evaluasi Belajar Tengah Semester & Perencanaan Minat Bakat"
            className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
          />
        </div>

        {/* Pilihan Siswa Binaan */}
        <div className="border border-slate-200 rounded-xl p-4 bg-slate-50/70 space-y-3">
          <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <label className="text-xs font-bold text-[#0f2942]">
              Pilih Siswa yang Dibina ({form.studentIds.length} terpilih)
            </label>
            <input
              type="text"
              placeholder="Cari nama siswa..."
              value={studentSearch}
              onChange={(e) => setStudentSearch(e.target.value)}
              className="px-3 py-1.5 rounded-lg border border-slate-300 text-xs bg-white w-full sm:w-56"
            />
          </div>
          {students.length === 0 ? (
            <p className="text-xs text-amber-700">
              Belum ada siswa di database. Silakan tambahkan siswa di menu <strong>Data Siswa Binaan</strong>.
            </p>
          ) : (
            <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2 max-h-48 overflow-y-auto pr-1">
              {filteredStudents.map((s) => {
                const selected = form.studentIds.includes(s.id);
                return (
                  <button
                    key={s.id}
                    type="button"
                    onClick={() => toggleStudent(s.id)}
                    className={`flex items-center justify-between px-3 py-2 rounded-lg border text-left text-xs transition ${
                      selected
                        ? 'bg-[#0f2942] text-white border-[#0f2942] font-semibold'
                        : 'bg-white text-slate-700 border-slate-200 hover:border-[#0f2942]/50'
                    }`}
                  >
                    <span className="truncate">
                      {s.nama} <span className="opacity-70">({s.kelas})</span>
                    </span>
                    {selected && <Check className="w-3.5 h-3.5 text-amber-400 shrink-0 ml-1" />}
                  </button>
                );
              })}
            </div>
          )}
        </div>

        <div className="flex justify-end gap-2">
          {form.id && (
            <button
              type="button"
              onClick={() => setForm(createDefaultForm())}
              className="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium"
            >
              Batal Edit
            </button>
          )}
          <button
            type="submit"
            className="px-6 py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-sm font-semibold flex items-center gap-2 shadow-sm"
          >
            <Save className="w-4 h-4 text-amber-400" />
            {form.id ? 'Simpan Perubahan Pertemuan' : 'Simpan Pertemuan Baru'}
          </button>
        </div>
      </form>

      {/* Daftar Pertemuan Tersimpan */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <h3 className="text-sm font-bold text-[#0f2942]">Daftar Pertemuan Pembinaan ({meetings.length})</h3>
        {meetings.length === 0 ? (
          <p className="text-sm text-slate-400 text-center py-8">Belum ada pertemuan yang dibuat.</p>
        ) : (
          <div className="space-y-3">
            {meetings.map((m) => {
              const names = (m.studentIds || []).map((id) => studentsMap[id]?.nama).filter(Boolean);
              return (
                <div
                  key={m.id}
                  className="p-4 rounded-xl border border-slate-200 hover:border-[#0f2942]/40 transition flex flex-col lg:flex-row lg:items-center justify-between gap-3"
                >
                  <div className="space-y-1">
                    <div className="flex flex-wrap items-center gap-2">
                      <span className="px-2 py-0.5 rounded-md bg-[#0f2942] text-amber-300 font-mono text-[11px] font-bold">
                        {m.kodeLaporan}
                      </span>
                      <span className="text-xs font-bold text-slate-700">
                        Pertemuan Ke-{m.nomorPertemuan} • {formatTanggalID(m.tanggal)}
                      </span>
                      <span className="px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 text-[11px]">
                        {m.jenisPertemuan}
                      </span>
                    </div>
                    <p className="text-sm font-bold text-[#0f2942]">{m.topikUtama || '(Tanpa Topik)'}</p>
                    <p className="text-xs text-slate-600">
                      Siswa: <strong>{names.length > 0 ? names.join(', ') : 'Belum dipilih'}</strong> • Tempat: {m.tempat}
                    </p>
                  </div>
                  <div className="flex flex-wrap items-center gap-1.5">
                    <button
                      onClick={() => onOpenModule('pemantauan', m.id)}
                      className="px-2.5 py-1.5 rounded-lg bg-blue-50 hover:bg-blue-100 text-[#0f2942] text-xs font-semibold"
                    >
                      5 Aspek
                    </button>
                    <button
                      onClick={() => onOpenModule('topik', m.id)}
                      className="px-2.5 py-1.5 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-900 text-xs font-semibold"
                    >
                      Topik & TL
                    </button>
                    <button
                      onClick={() => onOpenModule('lampiran', m.id)}
                      className="px-2.5 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-semibold"
                    >
                      Lampiran
                    </button>
                    <button
                      onClick={() => onOpenModule('generator', m.id)}
                      className="px-2.5 py-1.5 rounded-lg bg-[#0f2942] text-white text-xs font-semibold"
                    >
                      Cetak/PDF
                    </button>
                    <button
                      onClick={() => setForm(m)}
                      className="p-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700"
                      title="Edit Identitas Pertemuan"
                    >
                      <Edit className="w-3.5 h-3.5" />
                    </button>
                    <button
                      onClick={() => onDelete(m.id, m.kodeLaporan)}
                      className="p-1.5 rounded-lg bg-red-50 hover:bg-red-100 text-red-600"
                      title="Hapus"
                    >
                      <Trash2 className="w-3.5 h-3.5" />
                    </button>
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 6: FORMULIR PEMANTAUAN PERKEMBANGAN SISWA (5 ASPEK + RIWAYAT SEBELUMNYA)
// ============================================================================
function PemantauanView({
  meetings,
  activeMeeting,
  onSelectMeeting,
  studentsMap,
  onSaveMeeting,
  onGoTo,
}) {
  const [pemantauan, setPemantauan] = useState(createEmptyPemantauan());
  const [showGuide, setShowGuide] = useState(false);
  const [showPrevHistory, setShowPrevHistory] = useState(false);

  useEffect(() => {
    if (activeMeeting) {
      setPemantauan({
        ...createEmptyPemantauan(),
        ...(activeMeeting.pemantauan || {}),
      });
    }
  }, [activeMeeting]);

  const previousMeetingsForSameStudents = useMemo(() => {
    if (!activeMeeting || !activeMeeting.studentIds?.length) return [];
    return meetings.filter(
      (m) =>
        m.id !== activeMeeting.id &&
        (m.studentIds || []).some((sid) => activeMeeting.studentIds.includes(sid))
    );
  }, [meetings, activeMeeting]);

  if (!activeMeeting) {
    return (
      <div className="bg-white rounded-2xl border border-slate-200 p-10 text-center space-y-3">
        <ClipboardList className="w-10 h-10 text-slate-300 mx-auto" />
        <h3 className="font-bold text-[#0f2942]">Belum Ada Pertemuan Dipilih</h3>
        <p className="text-sm text-slate-500">Buat pertemuan pembinaan terlebih dahulu untuk mengisi formulir pemantauan 5 aspek.</p>
        <button
          onClick={() => onGoTo('pertemuan')}
          className="px-4 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold"
        >
          Ke Menu Pertemuan & Pembinaan
        </button>
      </div>
    );
  }

  const updateField = (aspekKey, field, value) => {
    setPemantauan((prev) => ({
      ...prev,
      [aspekKey]: {
        ...(prev[aspekKey] || { deskripsi: '', tindakLanjut: '', keterangan: '' }),
        [field]: value,
      },
    }));
  };

  const handleSave = async () => {
    await onSaveMeeting({ ...activeMeeting, pemantauan });
  };

  const studentNames = (activeMeeting.studentIds || [])
    .map((id) => studentsMap[id]?.nama)
    .filter(Boolean)
    .join(', ');

  return (
    <div className="space-y-5">
      {/* Pemilih Pertemuan & Aksi */}
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-col md:flex-row md:items-center justify-between gap-3">
        <div className="flex-1">
          <label className="block text-[11px] font-bold uppercase text-slate-500 mb-1">
            Pertemuan Aktif yang Sedang Diisi
          </label>
          <select
            value={activeMeeting.id}
            onChange={(e) => onSelectMeeting(e.target.value)}
            className="w-full md:max-w-lg px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-[#0f2942] bg-white"
          >
            {meetings.map((m) => (
              <option key={m.id} value={m.id}>
                [{m.kodeLaporan}] Pertemuan {m.nomorPertemuan} — {formatTanggalID(m.tanggal)} — {m.topikUtama}
              </option>
            ))}
          </select>
          <p className="text-xs text-slate-500 mt-1">
            Siswa Binaan: <strong className="text-slate-700">{studentNames || '-'}</strong>
          </p>
        </div>

        <div className="flex flex-wrap gap-2">
          <button
            type="button"
            onClick={() => setShowGuide((v) => !v)}
            className="px-3.5 py-2 rounded-xl bg-amber-50 border border-amber-300 text-amber-900 text-xs font-semibold flex items-center gap-1.5"
          >
            <HelpCircle className="w-4 h-4" />
            {showGuide ? 'Sembunyikan Panduan' : 'Panduan Pengisian'}
          </button>
          <button
            type="button"
            onClick={() => setShowPrevHistory((v) => !v)}
            className="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold flex items-center gap-1.5"
          >
            <History className="w-4 h-4" />
            Riwayat Sebelumnya ({previousMeetingsForSameStudents.length})
          </button>
          <button
            type="button"
            onClick={handleSave}
            className="px-5 py-2 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 shadow-sm"
          >
            <Save className="w-4 h-4 text-amber-400" /> Simpan Pemantauan
          </button>
        </div>
      </div>

      {/* Panel Riwayat Pemantauan Sebelumnya */}
      {showPrevHistory && (
        <div className="bg-blue-50/70 border border-blue-200 rounded-2xl p-4 space-y-3">
          <h4 className="text-xs font-bold text-[#0f2942] uppercase">
            Catatan Pemantauan Pertemuan Sebelumnya untuk Siswa Terkait
          </h4>
          {previousMeetingsForSameStudents.length === 0 ? (
            <p className="text-xs text-slate-500">Belum ada catatan pertemuan sebelumnya untuk siswa ini.</p>
          ) : (
            <div className="space-y-2 max-h-60 overflow-y-auto">
              {previousMeetingsForSameStudents.map((pm) => (
                <div key={pm.id} className="bg-white p-3 rounded-xl border border-blue-100 text-xs space-y-1">
                  <div className="font-bold text-[#0f2942]">
                    Pertemuan {pm.nomorPertemuan} ({formatTanggalID(pm.tanggal)}) — {pm.topikUtama}
                  </div>
                  {ASPEK_PEMANTAUAN.map((asp) =>
                    pm.pemantauan?.[asp.key]?.deskripsi ? (
                      <p key={asp.key} className="text-slate-600">
                        <strong>{asp.label}:</strong> {pm.pemantauan[asp.key].deskripsi}
                      </p>
                    ) : null
                  )}
                </div>
              ))}
            </div>
          )}
        </div>
      )}

      {/* 5 Aspek Pemantauan */}
      <div className="space-y-4">
        {ASPEK_PEMANTAUAN.map((asp, idx) => {
          const val = pemantauan[asp.key] || { deskripsi: '', tindakLanjut: '', keterangan: '' };
          return (
            <div key={asp.key} className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-3">
              <div className="flex items-center justify-between border-b border-slate-100 pb-2.5">
                <h4 className="text-sm font-bold text-[#0f2942] flex items-center gap-2">
                  <span className="w-6 h-6 rounded-full bg-[#0f2942] text-amber-400 text-xs flex items-center justify-center">
                    {idx + 1}
                  </span>
                  Aspek {asp.label}
                </h4>
                <span className="text-[11px] text-slate-400">Isi jika relevan dengan pertemuan ini</span>
              </div>

              {showGuide && (
                <div className="p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-950 space-y-1">
                  <p><strong>Panduan Deskripsi:</strong> {asp.panduanDeskripsi}</p>
                  <p><strong>Panduan Tindak Lanjut:</strong> {asp.panduanTindakLanjut}</p>
                  <p><strong>Panduan Keterangan:</strong> {asp.panduanKeterangan}</p>
                </div>
              )}

              <div className="grid grid-cols-1 lg:grid-cols-3 gap-4">
                <div>
                  <label className="block text-xs font-semibold text-slate-700 mb-1">
                    Deskripsi Perkembangan
                  </label>
                  <textarea
                    rows={3}
                    value={val.deskripsi}
                    onChange={(e) => updateField(asp.key, 'deskripsi', e.target.value)}
                    placeholder={`Catat perkembangan ${asp.label.toLowerCase()} peserta didik...`}
                    className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:border-[#0f2942] outline-none"
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold text-slate-700 mb-1">
                    Tindak Lanjut yang Dilakukan
                  </label>
                  <textarea
                    rows={3}
                    value={val.tindakLanjut}
                    onChange={(e) => updateField(asp.key, 'tindakLanjut', e.target.value)}
                    placeholder="Langkah pendampingan atau solusi yang dilakukan..."
                    className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:border-[#0f2942] outline-none"
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold text-slate-700 mb-1">
                    Keterangan Tambahan
                  </label>
                  <textarea
                    rows={3}
                    value={val.keterangan}
                    onChange={(e) => updateField(asp.key, 'keterangan', e.target.value)}
                    placeholder="Catatan pendukung (opsional)..."
                    className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:border-[#0f2942] outline-none"
                  />
                </div>
              </div>
            </div>
          );
        })}
      </div>

      <div className="flex justify-end gap-3">
        <button
          onClick={handleSave}
          className="px-6 py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-sm font-semibold flex items-center gap-2 shadow-sm"
        >
          <Save className="w-4 h-4 text-amber-400" /> Simpan Semua Aspek
        </button>
        <button
          onClick={async () => {
            await handleSave();
            onGoTo('topik');
          }}
          className="px-5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-[#0f2942] text-sm font-bold"
        >
          Lanjut ke Topik & Tindak Lanjut →
        </button>
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 7: TOPIK PEMBAHASAN, TINDAK LANJUT & GENERATOR DESKRIPSI OTOMATIS
// ============================================================================
function TopikTindakLanjutView({
  meetings,
  activeMeeting,
  onSelectMeeting,
  studentsMap,
  onSaveMeeting,
  onGoTo,
  showToast,
}) {
  const [topikDetail, setTopikDetail] = useState(createEmptyTopik());
  const [deskripsiOtomatis, setDeskripsiOtomatis] = useState(createEmptyDeskripsiOtomatis());

  useEffect(() => {
    if (activeMeeting) {
      setTopikDetail({ ...createEmptyTopik(), ...(activeMeeting.topikDetail || {}) });
      setDeskripsiOtomatis({
        ...createEmptyDeskripsiOtomatis(),
        ...(activeMeeting.deskripsiOtomatis || {}),
      });
    }
  }, [activeMeeting]);

  if (!activeMeeting) {
    return (
      <div className="bg-white rounded-2xl border border-slate-200 p-10 text-center space-y-3">
        <MessageSquareText className="w-10 h-10 text-slate-300 mx-auto" />
        <p className="text-sm text-slate-500">Pilih atau buat pertemuan terlebih dahulu.</p>
        <button onClick={() => onGoTo('pertemuan')} className="px-4 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold">
          Ke Pertemuan & Pembinaan
        </button>
      </div>
    );
  }

  const handleGenerateNarasi = () => {
    const draftMeeting = { ...activeMeeting, topikDetail };
    const generated = generateFormalNarrative(draftMeeting, studentsMap);
    setDeskripsiOtomatis(generated);
    showToast('Deskripsi laporan resmi berhasil disusun secara otomatis dari data Anda.');
  };

  const handleSave = async () => {
    await onSaveMeeting({ ...activeMeeting, topikDetail, deskripsiOtomatis });
  };

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <select
          value={activeMeeting.id}
          onChange={(e) => onSelectMeeting(e.target.value)}
          className="flex-1 max-w-xl px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-[#0f2942] bg-white"
        >
          {meetings.map((m) => (
            <option key={m.id} value={m.id}>
              [{m.kodeLaporan}] Pertemuan {m.nomorPertemuan} — {formatTanggalID(m.tanggal)} — {m.topikUtama}
            </option>
          ))}
        </select>
        <button
          onClick={handleSave}
          className="px-5 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold flex items-center gap-2"
        >
          <Save className="w-4 h-4 text-amber-400" /> Simpan Data
        </button>
      </div>

      {/* Bagian 1: Topik yang Dibahas */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <h3 className="text-sm font-bold text-[#0f2942] border-b border-slate-100 pb-2">
          1. Topik Pembahasan & Hasil Diskusi
        </h3>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          {[
            ['permasalahanKebutuhan', 'Permasalahan atau Kebutuhan Siswa'],
            ['halPerhatian', 'Hal-hal yang Menjadi Perhatian'],
            ['hasilDiskusi', 'Hasil Diskusi dengan Siswa'],
            ['potensiPerkembangan', 'Potensi dan Perkembangan Siswa'],
          ].map(([key, label]) => (
            <div key={key}>
              <label className="block text-xs font-semibold text-slate-700 mb-1">{label}</label>
              <textarea
                rows={3}
                value={topikDetail[key]}
                onChange={(e) => setTopikDetail({ ...topikDetail, [key]: e.target.value })}
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          ))}
        </div>
      </div>

      {/* Bagian 2: Tindak Lanjut */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <h3 className="text-sm font-bold text-[#0f2942] border-b border-slate-100 pb-2">
          2. Tindak Lanjut Pembinaan
        </h3>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          {[
            ['rencanaGuruWali', 'Rencana Tindakan Guru Wali'],
            ['rekomendasiSiswa', 'Rekomendasi kepada Siswa'],
            ['koordinasiOrtu', 'Koordinasi dengan Orang Tua / Wali'],
            ['koordinasiMapelBK', 'Koordinasi dengan Guru Mapel atau BK (Jika Diperlukan)'],
            ['targetBerikutnya', 'Target Perkembangan pada Pertemuan Berikutnya'],
          ].map(([key, label]) => (
            <div key={key} className={key === 'targetBerikutnya' ? 'md:col-span-2' : ''}>
              <label className="block text-xs font-semibold text-slate-700 mb-1">{label}</label>
              <textarea
                rows={2}
                value={topikDetail[key]}
                onChange={(e) => setTopikDetail({ ...topikDetail, [key]: e.target.value })}
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          ))}
        </div>
      </div>

      {/* Bagian 3: Kesimpulan Pertemuan */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <h3 className="text-sm font-bold text-[#0f2942] border-b border-slate-100 pb-2">
          3. Kesimpulan Pertemuan
        </h3>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          {[
            ['ringkasanHasil', 'Ringkasan Hasil Pembinaan'],
            ['catatanPenting', 'Catatan Penting'],
            ['rencanaPemantauanSelanjutnya', 'Rencana Pemantauan Selanjutnya'],
          ].map(([key, label]) => (
            <div key={key}>
              <label className="block text-xs font-semibold text-slate-700 mb-1">{label}</label>
              <textarea
                rows={3}
                value={topikDetail[key]}
                onChange={(e) => setTopikDetail({ ...topikDetail, [key]: e.target.value })}
                className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          ))}
        </div>
      </div>

      {/* Bagian 4: GENERATOR DESKRIPSI LAPORAN OTOMATIS */}
      <div className="bg-gradient-to-br from-[#0f2942] to-[#1a3f66] rounded-2xl p-6 text-white space-y-4 shadow-lg">
        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h3 className="text-base font-bold flex items-center gap-2">
              <Sparkles className="w-5 h-5 text-amber-400" />
              Generator Deskripsi Laporan Otomatis
            </h3>
            <p className="text-xs text-slate-200 mt-0.5">
              Menyusun narasi bahasa Indonesia formal, objektif, dan edukatif secara otomatis berdasarkan data yang telah Anda input (tanpa mengarang fakta). Hasil dapat diedit langsung.
            </p>
          </div>
          <button
            type="button"
            onClick={handleGenerateNarasi}
            className="px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-[#0f2942] text-xs sm:text-sm font-bold flex items-center gap-2 shrink-0 shadow-md"
          >
            <Sparkles className="w-4 h-4" /> Susun Deskripsi Otomatis
          </button>
        </div>

        <div className="grid grid-cols-1 gap-3 pt-2">
          {[
            ['deskripsiPerkembangan', 'Deskripsi Perkembangan Siswa'],
            ['ringkasanPemantauan', 'Ringkasan Hasil Pemantauan'],
            ['deskripsiTindakLanjut', 'Deskripsi Tindak Lanjut'],
            ['kesimpulanPembinaan', 'Kesimpulan Pembinaan'],
            ['rekomendasiBerikutnya', 'Rekomendasi Pendampingan Berikutnya'],
          ].map(([key, label]) => (
            <div key={key} className="bg-white/10 rounded-xl p-3">
              <label className="block text-xs font-semibold text-amber-300 mb-1">{label}</label>
              <textarea
                rows={2}
                value={deskripsiOtomatis[key]}
                onChange={(e) =>
                  setDeskripsiOtomatis({ ...deskripsiOtomatis, [key]: e.target.value })
                }
                placeholder="Klik tombol 'Susun Deskripsi Otomatis' atau ketik manual..."
                className="w-full px-3 py-2 rounded-lg bg-white text-slate-800 text-sm outline-none"
              />
            </div>
          ))}
        </div>

        <div className="flex justify-end gap-3 pt-2">
          <button
            onClick={handleSave}
            className="px-5 py-2.5 rounded-xl bg-white text-[#0f2942] font-bold text-sm flex items-center gap-2"
          >
            <Save className="w-4 h-4" /> Simpan Deskripsi
          </button>
          <button
            onClick={async () => {
              await handleSave();
              onGoTo('lampiran');
            }}
            className="px-5 py-2.5 rounded-xl bg-amber-400 text-[#0f2942] font-bold text-sm"
          >
            Lanjut ke Lampiran →
          </button>
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 8: RIWAYAT LAPORAN
// ============================================================================
function RiwayatLaporanView({
  meetings,
  school,
  gurusMap,
  studentsMap,
  onEdit,
  onOpenGenerator,
  onDuplicate,
  onDelete,
  showToast,
}) {
  const [filterTahun, setFilterTahun] = useState('');
  const [filterSemester, setFilterSemester] = useState('');
  const [filterKelas, setFilterKelas] = useState('');
  const [filterSiswa, setFilterSiswa] = useState('');
  const [dateFrom, setDateFrom] = useState('');
  const [dateTo, setDateTo] = useState('');

  const filtered = useMemo(() => {
    return meetings.filter((m) => {
      if (filterTahun && m.tahunAjaran !== filterTahun) return false;
      if (filterSemester && m.semester !== filterSemester) return false;
      if (filterKelas && (m.kelas || '').toLowerCase() !== filterKelas.toLowerCase()) return false;
      if (dateFrom && m.tanggal < dateFrom) return false;
      if (dateTo && m.tanggal > dateTo) return false;
      if (filterSiswa.trim()) {
        const q = filterSiswa.toLowerCase();
        const names = (m.studentIds || []).map((id) => (studentsMap[id]?.nama || '').toLowerCase());
        const matchTopic = (m.topikUtama || '').toLowerCase().includes(q);
        const matchKode = (m.kodeLaporan || '').toLowerCase().includes(q);
        if (!names.some((n) => n.includes(q)) && !matchTopic && !matchKode) return false;
      }
      return true;
    });
  }, [meetings, filterTahun, filterSemester, filterKelas, filterSiswa, dateFrom, dateTo, studentsMap]);

  const uniqueKelas = [...new Set(meetings.map((m) => m.kelas).filter(Boolean))];

  const quickPrint = (m) => {
    const html = buildOfficialReportHTML({
      meeting: m,
      school,
      guru: gurusMap[m.guruId],
      studentsMap,
    });
    if (!printHTMLDocument(html)) {
      showToast('Pop-up diblokir browser. Izinkan pop-up untuk mencetak PDF.', 'error');
    }
  };

  const quickWord = (m) => {
    const html = buildOfficialReportHTML({
      meeting: m,
      school,
      guru: gurusMap[m.guruId],
      studentsMap,
    });
    downloadWordDocument(html, `Laporan_Guru_Wali_${m.kodeLaporan}.doc`);
    showToast('Dokumen Word berhasil diunduh.');
  };

  return (
    <div className="space-y-5">
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
        <input
          type="text"
          placeholder="Cari siswa / topik / kode..."
          value={filterSiswa}
          onChange={(e) => setFilterSiswa(e.target.value)}
          className="lg:col-span-2 px-3 py-2 rounded-xl border border-slate-300 text-sm"
        />
        <select
          value={filterTahun}
          onChange={(e) => setFilterTahun(e.target.value)}
          className="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
        >
          <option value="">Semua Tahun Ajaran</option>
          {(school.daftarTahunAjaran || []).map((y) => (
            <option key={y} value={y}>{y}</option>
          ))}
        </select>
        <select
          value={filterSemester}
          onChange={(e) => setFilterSemester(e.target.value)}
          className="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
        >
          <option value="">Semua Semester</option>
          <option value="Ganjil">Ganjil</option>
          <option value="Genap">Genap</option>
        </select>
        <input
          type="date"
          value={dateFrom}
          onChange={(e) => setDateFrom(e.target.value)}
          title="Dari Tanggal"
          className="px-3 py-2 rounded-xl border border-slate-300 text-xs"
        />
        <input
          type="date"
          value={dateTo}
          onChange={(e) => setDateTo(e.target.value)}
          title="Sampai Tanggal"
          className="px-3 py-2 rounded-xl border border-slate-300 text-xs"
        />
        {uniqueKelas.length > 0 && (
          <select
            value={filterKelas}
            onChange={(e) => setFilterKelas(e.target.value)}
            className="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="">Semua Kelas</option>
            {uniqueKelas.map((k) => (
              <option key={k} value={k}>Kelas {k}</option>
            ))}
          </select>
        )}
      </div>

      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs overflow-x-auto">
        <table className="w-full text-sm text-left">
          <thead>
            <tr className="bg-slate-50 border-y border-slate-200 text-xs text-slate-600 uppercase">
              <th className="py-2.5 px-3">Kode</th>
              <th className="py-2.5 px-3">Tanggal</th>
              <th className="py-2.5 px-3">TA / Sem</th>
              <th className="py-2.5 px-3">Siswa Binaan</th>
              <th className="py-2.5 px-3">Topik</th>
              <th className="py-2.5 px-3 text-right">Aksi</th>
            </tr>
          </thead>
          <tbody className="divide-y divide-slate-100">
            {filtered.length === 0 ? (
              <tr>
                <td colSpan={6} className="py-10 text-center text-slate-400">
                  Tidak ada laporan yang sesuai dengan filter.
                </td>
              </tr>
            ) : (
              filtered.map((m) => {
                const names = (m.studentIds || []).map((id) => studentsMap[id]?.nama).filter(Boolean);
                return (
                  <tr key={m.id} className="hover:bg-slate-50">
                    <td className="py-2.5 px-3 font-mono text-xs font-bold text-[#0f2942]">{m.kodeLaporan}</td>
                    <td className="py-2.5 px-3 whitespace-nowrap">{formatTanggalID(m.tanggal)}</td>
                    <td className="py-2.5 px-3 whitespace-nowrap text-xs">
                      {m.tahunAjaran} ({m.semester})
                    </td>
                    <td className="py-2.5 px-3 max-w-xs truncate">{names.join(', ') || '-'}</td>
                    <td className="py-2.5 px-3 max-w-xs truncate">{m.topikUtama || '-'}</td>
                    <td className="py-2.5 px-3 text-right whitespace-nowrap space-x-1">
                      <button
                        onClick={() => onOpenGenerator(m.id)}
                        className="p-1.5 rounded-lg bg-blue-50 text-[#0f2942] hover:bg-blue-100"
                        title="Lihat & Preview Laporan"
                      >
                        <Eye className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => onEdit(m.id)}
                        className="p-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200"
                        title="Edit"
                      >
                        <Edit className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => onDuplicate(m)}
                        className="p-1.5 rounded-lg bg-amber-50 text-amber-800 hover:bg-amber-100"
                        title="Duplikasi Format Pertemuan"
                      >
                        <Copy className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => quickPrint(m)}
                        className="p-1.5 rounded-lg bg-emerald-50 text-emerald-700 hover:bg-emerald-100"
                        title="Cetak / Unduh PDF"
                      >
                        <Printer className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => quickWord(m)}
                        className="p-1.5 rounded-lg bg-indigo-50 text-indigo-700 hover:bg-indigo-100"
                        title="Unduh Word"
                      >
                        <FileDown className="w-3.5 h-3.5" />
                      </button>
                      <button
                        onClick={() => onDelete(m.id, m.kodeLaporan)}
                        className="p-1.5 rounded-lg bg-red-50 text-red-600 hover:bg-red-100"
                        title="Hapus"
                      >
                        <Trash2 className="w-3.5 h-3.5" />
                      </button>
                    </td>
                  </tr>
                );
              })
            )}
          </tbody>
        </table>
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 9: REKAPITULASI PERKEMBANGAN SISWA (PERTEMUAN 1 HINGGA TERAKHIR)
// ============================================================================
function RekapitulasiView({ students, meetings, school, activeGuru }) {
  const [selectedStudentId, setSelectedStudentId] = useState(students[0]?.id || '');

  useEffect(() => {
    if (!selectedStudentId && students.length > 0) {
      setSelectedStudentId(students[0].id);
    }
  }, [students, selectedStudentId]);

  const student = students.find((s) => s.id === selectedStudentId);

  const studentMeetings = useMemo(() => {
    if (!selectedStudentId) return [];
    return meetings
      .filter((m) => (m.studentIds || []).includes(selectedStudentId))
      .sort((a, b) => (a.tanggal || '').localeCompare(b.tanggal || ''));
  }, [meetings, selectedStudentId]);

  const handlePrintRecap = () => {
    if (!student) return;
    const rowsHtml = studentMeetings
      .map(
        (m, idx) => `
      <tr>
        <td style="text-align:center;">${idx + 1}</td>
        <td>${formatTanggalID(m.tanggal)}</td>
        <td>${m.topikUtama || '-'}</td>
        <td>
          ${ASPEK_PEMANTAUAN.map((a) =>
            m.pemantauan?.[a.key]?.deskripsi
              ? `<div><strong>${a.label}:</strong> ${m.pemantauan[a.key].deskripsi}</div>`
              : ''
          ).join('') || '-'}
        </td>
        <td>${m.topikDetail?.ringkasanHasil || m.deskripsiOtomatis?.kesimpulanPembinaan || '-'}</td>
      </tr>
    `
      )
      .join('');

    const html = `<!DOCTYPE html><html><head><meta charset="utf-8"/><title>Rekap ${student.nama}</title>
      <style>
        @page { size: A4 landscape; margin: 15mm; }
        body { font-family: 'Times New Roman', serif; font-size: 11pt; }
        table { width:100%; border-collapse:collapse; margin-top:12px; }
        th, td { border:1px solid #334155; padding:6px; vertical-align:top; text-align:left; }
        th { background:#0f2942; color:#fff; }
      </style></head><body>
      <h2 style="margin:0;color:#0f2942;">REKAPITULASI PERKEMBANGAN PESERTA DIDIK</h2>
      <p style="margin:4px 0 12px;">${school.namaSekolah} | Nama Siswa: <strong>${student.nama}</strong> (${student.nis || '-'}) | Kelas ${student.kelas} (Fase ${student.fase}) | Guru Wali: ${activeGuru?.nama || '-'}</p>
      <table>
        <thead><tr><th>No</th><th>Tanggal</th><th>Topik</th><th>Catatan 5 Aspek Pemantauan</th><th>Kesimpulan & Tindak Lanjut</th></tr></thead>
        <tbody>${rowsHtml || '<tr><td colspan="5" style="text-align:center;">Belum ada catatan pertemuan.</td></tr>'}</tbody>
      </table>
      </body></html>`;
    printHTMLDocument(html);
  };

  return (
    <div className="space-y-5">
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div className="flex-1">
          <label className="block text-xs font-bold text-slate-600 mb-1">
            Pilih Siswa Binaan untuk Melihat Kesinambungan Pembinaan
          </label>
          <select
            value={selectedStudentId}
            onChange={(e) => setSelectedStudentId(e.target.value)}
            className="w-full sm:max-w-md px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-[#0f2942] bg-white"
          >
            <option value="">-- Pilih Siswa --</option>
            {students.map((s) => (
              <option key={s.id} value={s.id}>
                {s.nama} — Kelas {s.kelas} (NIS: {s.nis || '-'})
              </option>
            ))}
          </select>
        </div>
        {student && (
          <button
            onClick={handlePrintRecap}
            className="px-4 py-2 rounded-xl bg-[#0f2942] text-white text-xs sm:text-sm font-semibold flex items-center gap-2 self-start sm:self-end"
          >
            <Printer className="w-4 h-4 text-amber-400" /> Cetak Rekap Siswa (PDF)
          </button>
        )}
      </div>

      {student ? (
        <div className="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div className="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
            <div>
              <h3 className="text-lg font-bold text-[#0f2942]">{student.nama}</h3>
              <p className="text-xs text-slate-500">
                NIS/NISN: {student.nis || '-'} • Kelas {student.kelas} • Fase {student.fase} • Total Pembinaan:{' '}
                <strong>{studentMeetings.length} Pertemuan</strong>
              </p>
            </div>
          </div>

          {studentMeetings.length === 0 ? (
            <p className="text-sm text-slate-400 text-center py-8">
              Siswa ini belum memiliki riwayat pertemuan pembinaan.
            </p>
          ) : (
            <div className="space-y-4">
              {studentMeetings.map((m, idx) => (
                <div key={m.id} className="relative pl-6 border-l-2 border-amber-400 space-y-2">
                  <div className="w-3.5 h-3.5 rounded-full bg-[#0f2942] border-2 border-amber-400 absolute -left-[8px] top-1" />
                  <div className="flex flex-wrap items-center gap-2">
                    <span className="text-xs font-bold px-2 py-0.5 rounded bg-[#0f2942] text-white">
                      Pertemuan #{idx + 1}
                    </span>
                    <span className="text-xs font-semibold text-slate-600">
                      {formatTanggalID(m.tanggal)} ({m.tahunAjaran} - {m.semester})
                    </span>
                    <span className="text-xs text-amber-700 font-semibold">{m.topikUtama}</span>
                  </div>
                  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-2">
                    {ASPEK_PEMANTAUAN.map((asp) => {
                      const val = m.pemantauan?.[asp.key];
                      if (!val?.deskripsi?.trim()) return null;
                      return (
                        <div key={asp.key} className="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
                          <div className="font-bold text-[#0f2942] mb-1">{asp.label}</div>
                          <p className="text-slate-700">{val.deskripsi}</p>
                          {val.tindakLanjut && (
                            <p className="text-emerald-700 mt-1">
                              <strong>Tindak Lanjut:</strong> {val.tindakLanjut}
                            </p>
                          )}
                        </div>
                      );
                    })}
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>
      ) : (
        <div className="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400 text-sm">
          Pilih siswa untuk melihat rekapitulasi perkembangan dari pertemuan pertama hingga terakhir.
        </div>
      )}
    </div>
  );
}

// ============================================================================
// MODUL 10: LAMPIRAN DAFTAR HADIR & DOKUMENTASI FOTO
// ============================================================================
function LampiranDokumentasiView({
  meetings,
  activeMeeting,
  onSelectMeeting,
  students,
  studentsMap,
  school,
  activeGuru,
  onSaveMeeting,
  askConfirm,
  showToast,
}) {
  const [daftarHadir, setDaftarHadir] = useState([]);
  const [dokumentasi, setDokumentasi] = useState([]);
  const [addStudentId, setAddStudentId] = useState('');

  useEffect(() => {
    if (activeMeeting) {
      setDaftarHadir(activeMeeting.daftarHadir || []);
      setDokumentasi(activeMeeting.dokumentasi || []);
    }
  }, [activeMeeting]);

  if (!activeMeeting) {
    return (
      <div className="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400 text-sm">
        Buat pertemuan terlebih dahulu untuk mengelola Daftar Hadir dan Dokumentasi Foto.
      </div>
    );
  }

  const handleAddParticipant = () => {
    if (!addStudentId) return;
    if (daftarHadir.some((d) => d.studentId === addStudentId)) {
      showToast('Siswa sudah ada di daftar hadir.', 'error');
      return;
    }
    const st = studentsMap[addStudentId];
    if (!st) return;
    setDaftarHadir((prev) => [
      ...prev,
      { studentId: st.id, nama: st.nama, kelas: st.kelas, status: 'Hadir', keterangan: '' },
    ]);
    setAddStudentId('');
  };

  const handlePhotoUpload = async (e) => {
    const files = Array.from(e.target.files || []);
    if (!files.length) return;
    try {
      const uploaded = [];
      for (const f of files) {
        const dataUrl = await compressImageToBase64(f, 680, 0.7);
        uploaded.push({
          id: `foto_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
          dataUrl,
          caption: `Dokumentasi kegiatan pembinaan (${formatTanggalID(activeMeeting.tanggal)})`,
          includeInReport: true,
        });
      }
      setDokumentasi((prev) => [...prev, ...uploaded]);
      showToast(`${uploaded.length} foto berhasil diunggah. Klik Simpan Lampiran.`);
    } catch (err) {
      showToast('Gagal memproses foto.', 'error');
    }
    e.target.value = '';
  };

  const handleSave = async () => {
    await onSaveMeeting({ ...activeMeeting, daftarHadir, dokumentasi });
  };

  const handlePrintDaftarHadir = () => {
    const rows = daftarHadir
      .map(
        (r, i) => `
      <tr>
        <td style="text-align:center;">${i + 1}</td>
        <td>${r.nama}</td>
        <td style="text-align:center;">${r.kelas || '-'}</td>
        <td style="text-align:center;font-weight:bold;">${r.status}</td>
        <td style="height:28px;"></td>
        <td>${r.keterangan || '-'}</td>
      </tr>
    `
      )
      .join('');
    const html = `<!DOCTYPE html><html><head><meta charset="utf-8"/><title>Daftar Hadir</title>
      <style>
        @page { size: A4 portrait; margin: 20mm; }
        body { font-family: 'Times New Roman', serif; font-size: 12pt; }
        table { width:100%; border-collapse:collapse; margin-top:14px; }
        th, td { border:1px solid #334155; padding:7px; }
        th { background:#0f2942; color:#fff; }
      </style></head><body>
      <div style="text-align:center;border-bottom:2px solid #0f2942;padding-bottom:8px;margin-bottom:14px;">
        <strong>${school.namaDinas}</strong><br/>
        <strong style="font-size:14pt;color:#0f2942;">${school.namaSekolah}</strong><br/>
        <span>DAFTAR HADIR PERTEMUAN PEMBINAAN GURU WALI</span>
      </div>
      <p>Tanggal: ${formatTanggalID(activeMeeting.tanggal)} | Pertemuan Ke-${activeMeeting.nomorPertemuan} | Topik: ${activeMeeting.topikUtama || '-'} | Guru Wali: ${activeGuru?.nama || activeMeeting.namaGuruWali || '-'}</p>
      <table>
        <thead><tr><th>No</th><th>Nama Siswa</th><th>Kelas</th><th>Status</th><th>Tanda Tangan</th><th>Keterangan</th></tr></thead>
        <tbody>${rows || '<tr><td colspan="6" style="text-align:center;">Kosong</td></tr>'}</tbody>
      </table>
      </body></html>`;
    printHTMLDocument(html);
  };

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <select
          value={activeMeeting.id}
          onChange={(e) => onSelectMeeting(e.target.value)}
          className="flex-1 max-w-xl px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-[#0f2942] bg-white"
        >
          {meetings.map((m) => (
            <option key={m.id} value={m.id}>
              [{m.kodeLaporan}] Pertemuan {m.nomorPertemuan} — {formatTanggalID(m.tanggal)}
            </option>
          ))}
        </select>
        <button
          onClick={handleSave}
          className="px-5 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold flex items-center gap-2"
        >
          <Save className="w-4 h-4 text-amber-400" /> Simpan Lampiran
        </button>
      </div>

      {/* 1. DAFTAR HADIR */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <div className="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">
          <h3 className="text-sm font-bold text-[#0f2942]">1. Daftar Hadir Pertemuan</h3>
          <button
            onClick={handlePrintDaftarHadir}
            className="px-3.5 py-1.5 rounded-lg bg-emerald-50 text-emerald-800 hover:bg-emerald-100 text-xs font-semibold flex items-center gap-1.5"
          >
            <Printer className="w-3.5 h-3.5" /> Cetak / PDF Daftar Hadir
          </button>
        </div>

        <div className="flex flex-wrap gap-2">
          <select
            value={addStudentId}
            onChange={(e) => setAddStudentId(e.target.value)}
            className="flex-1 min-w-52 px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="">-- Pilih Siswa dari Database untuk Ditambahkan --</option>
            {students.map((s) => (
              <option key={s.id} value={s.id}>
                {s.nama} ({s.kelas})
              </option>
            ))}
          </select>
          <button
            type="button"
            onClick={handleAddParticipant}
            className="px-4 py-2 rounded-xl bg-[#0f2942] text-white text-xs font-semibold flex items-center gap-1"
          >
            <Plus className="w-4 h-4 text-amber-400" /> Tambah Peserta
          </button>
        </div>

        <div className="overflow-x-auto">
          <table className="w-full text-sm text-left">
            <thead>
              <tr className="bg-slate-50 border-y border-slate-200 text-xs text-slate-600 uppercase">
                <th className="py-2 px-3 w-10">No</th>
                <th className="py-2 px-3">Nama Siswa</th>
                <th className="py-2 px-3">Kelas</th>
                <th className="py-2 px-3">Status Kehadiran</th>
                <th className="py-2 px-3">Keterangan</th>
                <th className="py-2 px-3 text-right">Hapus</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {daftarHadir.length === 0 ? (
                <tr>
                  <td colSpan={6} className="py-6 text-center text-slate-400 text-xs">
                    Belum ada peserta pada daftar hadir.
                  </td>
                </tr>
              ) : (
                daftarHadir.map((row, idx) => (
                  <tr key={idx}>
                    <td className="py-2 px-3">{idx + 1}</td>
                    <td className="py-2 px-3 font-medium">{row.nama}</td>
                    <td className="py-2 px-3">{row.kelas}</td>
                    <td className="py-2 px-3">
                      <select
                        value={row.status}
                        onChange={(e) => {
                          const next = [...daftarHadir];
                          next[idx] = { ...next[idx], status: e.target.value };
                          setDaftarHadir(next);
                        }}
                        className="px-2.5 py-1 rounded-lg border border-slate-300 text-xs bg-white font-semibold"
                      >
                        <option value="Hadir">Hadir</option>
                        <option value="Izin">Izin</option>
                        <option value="Sakit">Sakit</option>
                        <option value="Alpa">Alpa</option>
                      </select>
                    </td>
                    <td className="py-2 px-3">
                      <input
                        type="text"
                        value={row.keterangan || ''}
                        onChange={(e) => {
                          const next = [...daftarHadir];
                          next[idx] = { ...next[idx], keterangan: e.target.value };
                          setDaftarHadir(next);
                        }}
                        placeholder="Catatan..."
                        className="w-full px-2.5 py-1 rounded-lg border border-slate-200 text-xs"
                      />
                    </td>
                    <td className="py-2 px-3 text-right">
                      <button
                        onClick={() => setDaftarHadir((p) => p.filter((_, i) => i !== idx))}
                        className="p-1.5 rounded-lg bg-red-50 text-red-600 hover:bg-red-100"
                      >
                        <Trash2 className="w-3.5 h-3.5" />
                      </button>
                    </td>
                  </tr>
                ))
              )}
            </tbody>
          </table>
        </div>
      </div>

      {/* 2. DOKUMENTASI FOTO */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <div className="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">
          <div>
            <h3 className="text-sm font-bold text-[#0f2942]">2. Dokumentasi Foto Kegiatan</h3>
            <p className="text-xs text-slate-500">Unggah satu atau beberapa foto (JPG, JPEG, PNG). Otomatis dikompresi.</p>
          </div>
          <label className="px-4 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-[#0f2942] text-xs font-bold flex items-center gap-1.5 cursor-pointer">
            <ImageIcon className="w-4 h-4" /> Unggah Foto Kegiatan
            <input
              type="file"
              accept="image/jpeg,image/jpg,image/png"
              multiple
              onChange={handlePhotoUpload}
              className="hidden"
            />
          </label>
        </div>

        {dokumentasi.length === 0 ? (
          <div className="py-10 text-center text-slate-400 text-xs border-2 border-dashed border-slate-200 rounded-xl">
            Belum ada foto dokumentasi kegiatan yang diunggah.
          </div>
        ) : (
          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            {dokumentasi.map((foto, idx) => (
              <div key={foto.id} className="rounded-xl border border-slate-200 overflow-hidden bg-slate-50 flex flex-col">
                <img src={foto.dataUrl} alt={foto.caption} className="w-full h-44 object-cover bg-white" />
                <div className="p-3 space-y-2 flex-1 flex flex-col justify-between">
                  <input
                    type="text"
                    value={foto.caption}
                    onChange={(e) => {
                      const next = [...dokumentasi];
                      next[idx] = { ...next[idx], caption: e.target.value };
                      setDokumentasi(next);
                    }}
                    placeholder="Keterangan foto..."
                    className="w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs bg-white"
                  />
                  <div className="flex items-center justify-between pt-1">
                    <label className="flex items-center gap-1.5 text-xs text-slate-700 cursor-pointer">
                      <input
                        type="checkbox"
                        checked={foto.includeInReport !== false}
                        onChange={(e) => {
                          const next = [...dokumentasi];
                          next[idx] = { ...next[idx], includeInReport: e.target.checked };
                          setDokumentasi(next);
                        }}
                      />
                      Sertakan di Laporan
                    </label>
                    <button
                      onClick={() =>
                        askConfirm('Hapus Foto', 'Hapus foto dokumentasi ini?', () =>
                          setDokumentasi((p) => p.filter((x) => x.id !== foto.id))
                        )
                      }
                      className="p-1.5 rounded-lg bg-red-50 text-red-600 hover:bg-red-100"
                    >
                      <Trash2 className="w-3.5 h-3.5" />
                    </button>
                  </div>
                </div>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 11: GENERATOR LAPORAN RESMI A4 (PREVIEW + CETAK/PDF + WORD)
// ============================================================================
function GeneratorLaporanView({
  meetings,
  activeMeeting,
  onSelectMeeting,
  school,
  gurus,
  gurusMap,
  studentsMap,
  onSaveMeeting,
  onSaveTemplate,
  showToast,
}) {
  const [fontFamily, setFontFamily] = useState('Times New Roman');
  const [fontSize, setFontSize] = useState('12pt');
  const [includeKepsek, setIncludeKepsek] = useState(true);
  const [penutupText, setPenutupText] = useState('');
  const [keteranganTambahanLampiran, setKeteranganTambahanLampiran] = useState('');
  const [overrideGuruId, setOverrideGuruId] = useState('');
  const [templateName, setTemplateName] = useState('');

  useEffect(() => {
    if (activeMeeting) {
      setOverrideGuruId(activeMeeting.guruId || '');
      setPenutupText(activeMeeting.penutupCustom || '');
      setKeteranganTambahanLampiran(activeMeeting.keteranganLampiran || '');
    }
  }, [activeMeeting]);

  const htmlPreview = useMemo(() => {
    if (!activeMeeting) return '';
    const guru = gurusMap[overrideGuruId] || gurusMap[activeMeeting.guruId] || gurus[0];
    return buildOfficialReportHTML({
      meeting: activeMeeting,
      school,
      guru,
      studentsMap,
      options: {
        fontFamily,
        fontSize,
        includeKepsek,
        penutupText,
        keteranganTambahanLampiran,
      },
    });
  }, [
    activeMeeting,
    school,
    gurus,
    gurusMap,
    overrideGuruId,
    studentsMap,
    fontFamily,
    fontSize,
    includeKepsek,
    penutupText,
    keteranganTambahanLampiran,
  ]);

  if (!activeMeeting) {
    return (
      <div className="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400 text-sm">
        Belum ada pertemuan yang dapat dibuatkan laporan. Buat pertemuan terlebih dahulu.
      </div>
    );
  }

  const handlePrintPDF = () => {
    if (!printHTMLDocument(htmlPreview)) {
      showToast('Pop-up diblokir browser. Izinkan pop-up untuk mencetak / simpan PDF.', 'error');
    }
  };

  const handleExportWord = () => {
    downloadWordDocument(htmlPreview, `Laporan_Guru_Wali_${activeMeeting.kodeLaporan}.doc`);
    showToast('Dokumen Word (.doc) resmi berhasil diunduh.');
  };

  const handleSaveCustomizations = async () => {
    await onSaveMeeting({
      ...activeMeeting,
      guruId: overrideGuruId || activeMeeting.guruId,
      penutupCustom: penutupText,
      keteranganLampiran: keteranganTambahanLampiran,
    });
  };

  const handleSaveAsTemplate = async () => {
    if (!templateName.trim()) {
      showToast('Masukkan nama template terlebih dahulu.', 'error');
      return;
    }
    await onSaveTemplate({
      namaTemplate: templateName.trim(),
      topikUtama: activeMeeting.topikUtama,
      tempat: activeMeeting.tempat,
      pemantauan: activeMeeting.pemantauan,
      topikDetail: activeMeeting.topikDetail,
    });
    setTemplateName('');
  };

  return (
    <div className="space-y-5">
      {/* Kontrol Generator */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
        <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 border-b border-slate-100 pb-4">
          <div className="flex-1">
            <label className="block text-xs font-bold text-slate-600 mb-1">Pilih Pertemuan untuk Dicetak</label>
            <select
              value={activeMeeting.id}
              onChange={(e) => onSelectMeeting(e.target.value)}
              className="w-full max-w-xl px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-[#0f2942] bg-white"
            >
              {meetings.map((m) => (
                <option key={m.id} value={m.id}>
                  [{m.kodeLaporan}] Pertemuan {m.nomorPertemuan} — {formatTanggalID(m.tanggal)} — {m.topikUtama}
                </option>
              ))}
            </select>
          </div>

          <div className="flex flex-wrap gap-2">
            <button
              onClick={handlePrintPDF}
              className="px-4 py-2.5 rounded-xl bg-[#0f2942] hover:bg-[#163a5f] text-white text-xs sm:text-sm font-bold flex items-center gap-2 shadow-sm"
            >
              <Printer className="w-4 h-4 text-amber-400" /> Cetak / Simpan PDF (A4)
            </button>
            <button
              onClick={handleExportWord}
              className="px-4 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white text-xs sm:text-sm font-bold flex items-center gap-2 shadow-sm"
            >
              <FileDown className="w-4 h-4" /> Ekspor Word (.doc)
            </button>
          </div>
        </div>

        {/* Opsi Tata Letak & Penyesuaian Sebelum Cetak */}
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Font Dokumen</label>
            <select
              value={fontFamily}
              onChange={(e) => setFontFamily(e.target.value)}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"
            >
              <option value="Times New Roman">Times New Roman (Formal)</option>
              <option value="Arial">Arial (Modern)</option>
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Ukuran Huruf</label>
            <select
              value={fontSize}
              onChange={(e) => setFontSize(e.target.value)}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"
            >
              <option value="11pt">11 pt</option>
              <option value="12pt">12 pt</option>
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">Penandatangan Guru Wali</label>
            <select
              value={overrideGuruId}
              onChange={(e) => setOverrideGuruId(e.target.value)}
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"
            >
              <option value="">Default Pertemuan</option>
              {gurus.map((g) => (
                <option key={g.id} value={g.id}>{g.nama}</option>
              ))}
            </select>
          </div>
          <div className="flex items-end pb-2">
            <label className="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
              <input
                type="checkbox"
                checked={includeKepsek}
                onChange={(e) => setIncludeKepsek(e.target.checked)}
              />
              Sertakan TTD Kepala Sekolah
            </label>
          </div>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">
              Edit Paragraf Penutup (Opsional — kosongkan untuk teks standar resmi)
            </label>
            <textarea
              rows={2}
              value={penutupText}
              onChange={(e) => setPenutupText(e.target.value)}
              placeholder="Demikian laporan kegiatan pembinaan..."
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1">
              Keterangan Tambahan Lampiran (Halaman 6)
            </label>
            <textarea
              rows={2}
              value={keteranganTambahanLampiran}
              onChange={(e) => setKeteranganTambahanLampiran(e.target.value)}
              placeholder="Catatan tambahan pada lampiran jika diperlukan..."
              className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs"
            />
          </div>
        </div>

        <div className="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-100">
          <div className="flex items-center gap-2">
            <input
              type="text"
              value={templateName}
              onChange={(e) => setTemplateName(e.target.value)}
              placeholder="Simpan sebagai template baru..."
              className="px-3 py-1.5 rounded-lg border border-slate-300 text-xs w-56"
            />
            <button
              onClick={handleSaveAsTemplate}
              className="px-3 py-1.5 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-semibold"
            >
              Simpan Template
            </button>
          </div>
          <button
            onClick={handleSaveCustomizations}
            className="px-4 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-[#0f2942] text-xs font-semibold flex items-center gap-1.5"
          >
            <Save className="w-3.5 h-3.5" /> Simpan Penyesuaian Dokumen
          </button>
        </div>
      </div>

      {/* Live Preview A4 */}
      <div className="bg-slate-200 rounded-2xl p-4 sm:p-6 border border-slate-300">
        <div className="flex items-center justify-between mb-3">
          <span className="text-xs font-bold uppercase tracking-wider text-slate-600">
            Pratinjau Dokumen Resmi A4 (6 Halaman: Cover, Identitas, Pemantauan, Topik & TL, Penutup, Lampiran)
          </span>
        </div>
        <div className="bg-white rounded-xl shadow-xl overflow-hidden border border-slate-300">
          <iframe
            title="Pratinjau Laporan Resmi A4"
            srcDoc={htmlPreview}
            className="w-full h-[780px] border-0"
          />
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// MODUL 12: PENGATURAN KEAMANAN, TEMPLATE & BACKUP/RESTORE CLOUD
// ============================================================================
function PengaturanBackupView({
  user,
  school,
  securityConfig,
  gurus,
  students,
  meetings,
  templates,
  onSaveSecurity,
  onLockNow,
  onDeleteTemplate,
  onRestoreBackup,
  showToast,
}) {
  const [pin, setPin] = useState(securityConfig.pin || '123456');
  const [lockEnabled, setLockEnabled] = useState(Boolean(securityConfig.lockEnabled));

  useEffect(() => {
    setPin(securityConfig.pin || '123456');
    setLockEnabled(Boolean(securityConfig.lockEnabled));
  }, [securityConfig]);

  const handleDownloadBackup = () => {
    const payload = {
      exportedAt: new Date().toISOString(),
      app: 'Generator Laporan Guru Wali SMA',
      school,
      gurus,
      students,
      meetings,
      templates,
    };
    const blob = new Blob([JSON.stringify(payload, null, 2)], {
      type: 'application/json',
    });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `Backup_Guru_Wali_${new Date().toISOString().slice(0, 10)}.json`;
    a.click();
    URL.revokeObjectURL(url);
    showToast('File backup lengkap (.json) berhasil diunduh.');
  };

  const handleRestoreFile = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    try {
      const text = await file.text();
      const parsed = JSON.parse(text);
      if (!parsed.school && !parsed.students && !parsed.meetings) {
        showToast('Format file backup tidak valid.', 'error');
        return;
      }
      onRestoreBackup(parsed);
    } catch {
      showToast('Gagal membaca file backup JSON.', 'error');
    }
    e.target.value = '';
  };

  return (
    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
      {/* Keamanan & Hak Akses */}
      <div className="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-4">
        <div className="flex items-center gap-2 border-b border-slate-100 pb-3">
          <ShieldCheck className="w-5 h-5 text-[#0f2942]" />
          <h3 className="text-sm font-bold text-[#0f2942]">Keamanan & Kerahasiaan Data Siswa</h3>
        </div>
        <p className="text-xs text-slate-500">
          Aktifkan PIN Kunci Aplikasi untuk membatasi akses dokumen perkembangan peserta didik agar hanya dapat dibuka oleh Guru Wali yang berwenang.
        </p>

        <div className="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
          <span className="text-slate-500">ID Akun Cloud Terautentikasi:</span>
          <p className="font-mono font-semibold text-[#0f2942] break-all mt-0.5">{user?.uid || '-'}</p>
        </div>

        <label className="flex items-center gap-2.5 text-sm font-semibold text-slate-700 cursor-pointer">
          <input
            type="checkbox"
            checked={lockEnabled}
            onChange={(e) => setLockEnabled(e.target.checked)}
            className="w-4 h-4"
          />
          Aktifkan Layar Kunci PIN saat Aplikasi Dibuka
        </label>

        <div>
          <label className="block text-xs font-semibold text-slate-700 mb-1">PIN Akses Guru Wali (Minimal 4 digit)</label>
          <input
            type="password"
            value={pin}
            onChange={(e) => setPin(e.target.value)}
            className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
          />
        </div>

        <div className="flex flex-wrap gap-2 pt-2">
          <button
            onClick={() => {
              if (pin.trim().length < 4) {
                showToast('PIN minimal 4 karakter.', 'error');
                return;
              }
              onSaveSecurity({ lockEnabled, pin: pin.trim() });
            }}
            className="px-5 py-2 rounded-xl bg-[#0f2942] text-white text-sm font-semibold"
          >
            Simpan Pengaturan Keamanan
          </button>
          {lockEnabled && (
            <button
              onClick={onLockNow}
              className="px-4 py-2 rounded-xl bg-amber-100 text-amber-900 text-sm font-semibold"
            >
              Kunci Sekarang
            </button>
          )}
        </div>
      </div>

      {/* Backup & Restore Database */}
      <div className="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-4">
        <div className="flex items-center gap-2 border-b border-slate-100 pb-3">
          <RefreshCw className="w-5 h-5 text-[#0f2942]" />
          <h3 className="text-sm font-bold text-[#0f2942]">Backup & Pemulihan Database Cloud</h3>
        </div>
        <p className="text-xs text-slate-500">
          Seluruh data tersimpan otomatis di database cloud permanen. Anda juga dapat mengunduh salinan cadangan (.json) secara berkala atau memulihkan data dari file backup.
        </p>

        <div className="grid grid-cols-3 gap-2 text-center">
          <div className="p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div className="text-lg font-bold text-[#0f2942]">{gurus.length}</div>
            <div className="text-[11px] text-slate-500">Guru Wali</div>
          </div>
          <div className="p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div className="text-lg font-bold text-[#0f2942]">{students.length}</div>
            <div className="text-[11px] text-slate-500">Siswa</div>
          </div>
          <div className="p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div className="text-lg font-bold text-[#0f2942]">{meetings.length}</div>
            <div className="text-[11px] text-slate-500">Laporan</div>
          </div>
        </div>

        <div className="flex flex-wrap gap-3 pt-2">
          <button
            onClick={handleDownloadBackup}
            className="flex-1 py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold flex items-center justify-center gap-2"
          >
            <Download className="w-4 h-4" /> Unduh Backup (.json)
          </button>
          <label className="flex-1 py-2.5 px-4 rounded-xl bg-amber-400 hover:bg-amber-300 text-[#0f2942] text-sm font-bold flex items-center justify-center gap-2 cursor-pointer">
            <Upload className="w-4 h-4" /> Pulihkan Backup
            <input type="file" accept=".json" onChange={handleRestoreFile} className="hidden" />
          </label>
        </div>
      </div>

      {/* Manajemen Template Laporan */}
      <div className="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-4">
        <div className="flex items-center gap-2 border-b border-slate-100 pb-3">
          <BookOpen className="w-5 h-5 text-[#0f2942]" />
          <h3 className="text-sm font-bold text-[#0f2942]">Template Laporan Tersimpan ({templates.length})</h3>
        </div>
        {templates.length === 0 ? (
          <p className="text-xs text-slate-400">
            Belum ada template. Anda dapat menyimpan format pertemuan sebagai template melalui menu <strong>Generator Laporan</strong>.
          </p>
        ) : (
          <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-3">
            {templates.map((t) => (
              <div key={t.id} className="p-3.5 rounded-xl border border-slate-200 flex items-center justify-between gap-2">
                <div className="min-w-0">
                  <p className="text-sm font-bold text-[#0f2942] truncate">{t.namaTemplate}</p>
                  <p className="text-xs text-slate-500 truncate">{t.topikUtama || 'Format siap pakai'}</p>
                </div>
                <button
                  onClick={() => onDeleteTemplate(t.id, t.namaTemplate)}
                  className="p-1.5 rounded-lg bg-red-50 text-red-600 hover:bg-red-100 shrink-0"
                >
                  <Trash2 className="w-3.5 h-3.5" />
                </button>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
