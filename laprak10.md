# <h1 align="center">Laporan Praktikum Modul 10 - TREE (Bagian Pertama)</h1>
<p align="center">muh rifqi irwanto - 109082500016</p>

## Dasar Teori
Tree merupakan salah satu bentuk struktur data non-linear yang berfungsi untuk menyimpan informasi dalam susunan bertingkat atau hierarki. Berbeda dengan struktur data linear yang menyusun elemen secara berurutan, Tree menghubungkan setiap elemen melalui relasi antar simpul (node). Struktur ini mempunyai satu simpul utama yang disebut root sebagai titik awal, kemudian node lainnya terhubung melalui hubungan parent dan child. Node yang memiliki parent yang sama disebut sibling, sedangkan node yang tidak mempunyai child disebut leaf. Selain itu, terdapat istilah subtree yang menggambarkan bagian dari Tree yang membentuk struktur pohon tersendiri, serta height yang digunakan untuk mengetahui panjang maksimum tingkatan pada pohon tersebut [1].

Salah satu bentuk penerapan Tree adalah Binary Search Tree (BST), yaitu struktur pohon biner yang memiliki aturan khusus dalam menyimpan data. Setiap node hanya dapat mempunyai maksimal dua cabang, yaitu cabang kiri (left) dan cabang kanan (right). Pada BST, nilai yang berada di sebelah kiri suatu node harus lebih kecil daripada nilai node tersebut, sedangkan nilai pada cabang kanan harus lebih besar. Ketentuan ini membuat proses pengelolaan dan pencarian data menjadi lebih terarah karena program tidak perlu memeriksa seluruh node satu per satu [1].
### A. Rekursi (Recursive Function)

Rekursi adalah teknik pemrograman ketika suatu fungsi menjalankan kembali fungsi yang sama untuk menyelesaikan bagian permasalahan yang lebih sederhana. Proses tersebut berlangsung secara berulang sampai mencapai kondisi penghentian yang disebut base case. Tanpa adanya kondisi tersebut, pemanggilan fungsi dapat terus berlangsung dan menyebabkan penumpukan proses pada memori. Dalam struktur data Tree, rekursi banyak dimanfaatkan karena setiap cabang pohon mempunyai bentuk struktur yang serupa dengan pohon utamanya. Oleh sebab itu, operasi seperti penambahan data, pencarian, perhitungan jumlah node, dan traversal dapat diimplementasikan menggunakan pendekatan rekursif.

### B. Binary Search Tree dan Operasi Pengolahannya

Binary Search Tree merupakan struktur data yang menerapkan konsep pengurutan nilai pada setiap percabangan. Setiap node menyimpan informasi berupa data dan dua alamat penghubung menuju anak kiri maupun anak kanan. Dengan aturan tersebut, BST menyediakan beberapa operasi untuk mengelola informasi di dalamnya.

1. Penyisipan dan Pencarian Data

Operasi penyisipan (insert) bertujuan memasukkan nilai baru ke dalam pohon dengan melakukan perbandingan terhadap node yang sedang diperiksa. Apabila nilai yang dimasukkan lebih kecil, proses dilanjutkan menuju cabang kiri. Sebaliknya, jika nilainya lebih besar, pencarian posisi dilakukan melalui cabang kanan. Proses berhenti ketika ditemukan posisi kosong yang dapat digunakan untuk menyimpan node baru. Sementara itu, operasi pencarian (search) menggunakan aturan perbandingan yang sama untuk menentukan arah penelusuran hingga data ditemukan atau tidak terdapat lagi cabang yang dapat diperiksa.

2. Penghapusan dan Pencarian Nilai Ekstrem

Penghapusan (delete) merupakan proses menghilangkan node tertentu tanpa merusak ketentuan pengurutan pada BST. Penanganannya dibedakan berdasarkan jumlah anak yang dimiliki node tersebut. Node tanpa anak dapat langsung dihapus, node dengan satu anak dapat digantikan oleh anaknya, sedangkan node dengan dua anak memerlukan pengganti agar susunan pohon tetap valid. Selain itu, fungsi mostLeft digunakan untuk memperoleh nilai terkecil dengan mengikuti cabang kiri sampai batas terakhir, sedangkan mostRight digunakan untuk mendapatkan nilai terbesar melalui penelusuran cabang kanan.

3. Penelusuran Node (Tree Traversal)

Traversal merupakan metode untuk mengakses setiap node dalam pohon berdasarkan pola kunjungan tertentu. Pre-order mengunjungi node utama terlebih dahulu, kemudian dilanjutkan ke cabang kiri dan kanan. In-order melakukan kunjungan pada cabang kiri, node utama, lalu cabang kanan sehingga menghasilkan urutan menaik apabila diterapkan pada BST. Adapun Post-order mendahulukan kedua cabang sebelum mengunjungi node utama. Ketiga metode tersebut menggunakan rekursi untuk memastikan seluruh bagian pohon dapat ditelusuri.

4. Perhitungan Karakteristik Tree

Selain digunakan untuk menyimpan dan mencari data, BST juga dapat dianalisis melalui beberapa perhitungan. Jumlah node menunjukkan banyaknya elemen yang tersimpan di dalam pohon, sedangkan total informasi merupakan hasil penjumlahan seluruh nilai pada setiap node. Kedalaman (depth) digunakan untuk mengetahui jarak suatu node dari root, sementara kedalaman maksimum menunjukkan panjang lintasan terjauh dari root menuju node paling bawah. Perhitungan tersebut dapat dilakukan dengan menelusuri cabang kiri dan kanan secara rekursif.
### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H

// Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif
```
File rekursif.h berfungsi sebagai header yang menyediakan deklarasi fungsi pangkat_2() agar dapat digunakan oleh file program lainnya. Penggunaan include guard dengan nama REKURSIF_H bertujuan untuk menghindari pemuatan header yang sama secara berulang ketika proses kompilasi berlangsung. Dengan adanya deklarasi tersebut, implementasi fungsi dapat dipisahkan dari program utama sehingga susunan kode menjadi lebih terorganisasi.

### 2. rekursif.cpp

```C++
#include "rekursif.h"

//Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case)
    if (x == 0) {
        return 1;
    }
    // Pemanggilan fungsi itu sendiri (recursive case)
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```
Pada file rekursif.cpp terdapat realisasi dari fungsi pangkat_2() yang menggunakan mekanisme pemanggilan rekursif untuk memperoleh hasil perpangkatan dua. Fungsi ini memiliki kondisi penghentian ketika parameter x bernilai nol, yang akan menghasilkan nilai 1. Jika kondisi tersebut belum terpenuhi, fungsi akan mengalikan angka 2 dengan hasil pemanggilan fungsi berikutnya menggunakan parameter x yang dikurangi satu. Dengan demikian, proses perhitungan dilakukan secara bertahap sampai mencapai kondisi dasar.
### 3. main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
  int x;

  cout << "Menghitung pangkat 2 secara rekursif" << endl;
  cout << "Masukkan nilai x: ";
  cin >> x;

  if (x < 0) {
    cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
  } else {
    cout << "2" << x << " = " << pangkat_2(x) << endl;
  }

  return 0;
}
```
File main.cpp menjadi bagian yang menghubungkan interaksi pengguna dengan fungsi rekursif yang telah dibuat. Program meminta masukan berupa bilangan bulat, kemudian melakukan pemeriksaan untuk memastikan nilai yang diberikan tidak kurang dari nol. Apabila masukan memenuhi ketentuan, fungsi pangkat_2() dipanggil dan hasilnya ditampilkan pada layar. Sebaliknya, program memberikan pemberitahuan apabila pengguna memasukkan bilangan negatif.
## Guided #2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
  int angka;
  node left, right;
};

typedef node BinTree;

bool IsEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
Header bst.h digunakan untuk membangun kerangka ADT Binary Search Tree dengan mendefinisikan tipe data node yang terdiri atas nilai angka serta dua pointer penghubung ke cabang kiri dan kanan. File ini juga menyediakan deklarasi berbagai prosedur dan fungsi yang diperlukan dalam pengelolaan BST. Cakupannya meliputi pembuatan pohon, pengaturan memori, penambahan dan pencarian data, penghapusan node, penelusuran pohon, serta penghitungan karakteristik struktur Tree.
### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
Implementasi pada bst.cpp berisi kumpulan fungsi yang menjalankan proses pengolahan Binary Search Tree berdasarkan deklarasi pada header. Penambahan node dilakukan melalui perbandingan nilai secara rekursif, sedangkan pencarian menggunakan penelusuran bertahap untuk mengetahui keberadaan data sekaligus menampilkan hubungan node dengan parent, sibling, dan child. File ini juga menerapkan tiga pola traversal, yaitu Pre-order, In-order, dan Post-order. Pada bagian penghapusan, program menangani berbagai kemungkinan struktur node, termasuk penggunaan successor dari cabang kanan ketika node yang dihapus mempunyai dua anak. Fungsi tambahan lainnya digunakan untuk menemukan nilai minimum dan maksimum, menghitung banyak node, menentukan kedalaman pohon, serta membebaskan seluruh memori yang telah dialokasikan.

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
Program utama pada main.cpp dirancang menggunakan sistem menu agar setiap fitur Binary Search Tree dapat dijalankan secara terpisah sesuai pilihan pengguna. Perintah yang tersedia mencakup memasukkan data baru, menghapus elemen, melakukan pencarian, menampilkan hasil traversal, serta mengetahui jumlah dan tinggi node dalam pohon. Pengguna juga dapat melihat nilai terkecil dan terbesar melalui fungsi mostLeft dan mostRight, maupun mengosongkan seluruh struktur Tree. Perulangan do-while memastikan menu terus ditampilkan selama pengguna belum memilih perintah keluar, sedangkan switch-case bertugas mengarahkan program ke fungsi yang sesuai.

## Unguided 

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file “bstree.h”. Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    return 0;
}
```



Berdasarkan hasil pengujian, seluruh data berhasil dimasukkan ke dalam struktur Binary Search Tree sesuai aturan percabangan yang berlaku. Nilai yang lebih kecil ditempatkan pada bagian kiri, sedangkan nilai yang lebih besar diarahkan ke bagian kanan. Ketika fungsi InOrder() dijalankan, program menampilkan data dalam urutan dari nilai terendah hingga tertinggi, yaitu 1 - 2 - 3 - 4 - 5 - 6 - 7. Nilai 6 yang dimasukkan kembali tidak menambah simpul baru karena program mengabaikan data yang sudah tersedia di dalam pohon.
### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut: fungsi hitungJumlahNode( root:address ) : integer /* fungsi mengembalikan integer banyak node yang ada di dalam BST*/, fungsi hitungTotalInfo( root:address, start:integer ) : integer /* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/, fungsi hitungKedalaman( root:address, start:integer ) : integer /* fungsi rekursif mengembalikan integer kedalaman maksimal dari binary tree */.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungNode(root) << endl;
    cout << "total : " << hitungTotal(root) << endl;
    return 0;
}
```

### Output Unguided 2 :
<img width="200" height="81" alt="image" src="https://github.com/user-attachments/assets/e53da69a-6aaa-42bb-b178-1041b9d574b3" />


Hasil eksekusi menunjukkan bahwa fungsi tambahan dapat bekerja dengan baik dalam membaca dan mengolah informasi pada Binary Search Tree. Berdasarkan data yang dimasukkan, pohon mempunyai 7 node dengan akumulasi nilai sebesar 28. Adapun hasil perhitungan kedalaman maksimum adalah 5 karena lintasan terpanjang dari root menuju node terdalam melewati lima simpul. Hal ini membuktikan bahwa pendekatan rekursif dapat digunakan untuk memperoleh informasi struktur pohon melalui penelusuran setiap cabang tanpa perlu menghitungnya secara manual
### 3. Print tree secara pre-order dan post-order.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

void printPreorder(address root);
void PreOrder(address root);
void printPostorder(address root);
void PostOrder(address root);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void PreOrder(address root) {
    printPreorder(root);
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}

void PostOrder(address root) {
    printPostorder(root);
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    PreOrder(root);
    cout << endl;

    cout << "Post-order : ";
    PostOrder(root);
    cout << endl;

    return 0;
}
```
### Output Unguided 3 :
<img width="296" height="48" alt="image" src="https://github.com/user-attachments/assets/1c14b248-28ad-4be8-b0b9-49ee8777443f" />


Dari hasil program, diperoleh dua susunan keluaran yang berbeda meskipun berasal dari struktur pohon yang sama. Penelusuran Pre-order menghasilkan urutan 6 - 4 - 2 - 1 - 3 - 5 - 7, karena setiap node dicetak sebelum kedua cabangnya diperiksa. Sementara itu, penelusuran Post-order menghasilkan 1 - 3 - 2 - 5 - 4 - 7 - 6, karena proses pencetakan dilakukan setelah seluruh bagian anak selesai dikunjungi. Perbedaan tersebut menunjukkan bahwa urutan traversal ditentukan oleh posisi pemanggilan perintah pencetakan terhadap proses penelusuran cabang.
## Kesimpulan
Berdasarkan rangkaian kegiatan praktikum Modul 10, dapat disimpulkan bahwa struktur data Tree memiliki peranan penting dalam pengelolaan informasi yang tersusun secara hierarkis. Melalui penerapan Binary Search Tree menggunakan linked list, proses penyimpanan data dapat dilakukan secara dinamis dengan memanfaatkan hubungan antara node induk dan kedua node anaknya. Aturan perbandingan nilai pada BST juga membantu mengarahkan proses penyisipan maupun pencarian sehingga pengolahan data menjadi lebih sistematis.

Selain mempelajari pembentukan struktur pohon, praktikum ini memberikan pemahaman mengenai penggunaan rekursi dalam menyelesaikan operasi yang melibatkan percabangan. Penerapannya dapat ditemukan pada proses penelusuran, penghitungan jumlah simpul, penjumlahan seluruh informasi, hingga penentuan kedalaman maksimum pohon. Penggunaan metode In-order, Pre-order, dan Post-order juga memperlihatkan bahwa satu struktur Tree dapat menghasilkan urutan keluaran yang berbeda berdasarkan pola kunjungan yang diterapkan.

Dengan demikian, kegiatan praktikum ini memberikan pemahaman mengenai cara membangun, mengelola, dan menganalisis Binary Search Tree melalui implementasi ADT berbasis linked list. Penguasaan konsep tersebut menjadi dasar untuk memahami struktur data non-linear yang lebih kompleks serta penerapannya dalam pengolahan informasi secara terstruktur.
