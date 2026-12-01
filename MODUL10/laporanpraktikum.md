# <h1 align="center">Laporan Praktikum Modul 10 - Codeblocks IDE & Pengenalan Bahas C++ (Bagian Pertama)</h1>

<p align="center">ALIF RIZKI PANGESTU - 109082530004</p>

## Dasar Teori

### A. Konsep Rekursif <br>

Rekursif adalah proses pengulangan dengan cara kesamaan-diri, yaitu sebuah sub program yang memanggil dirinya sendiri selama kondisi pemanggilan terpenuhi. Sub program seperti prosedur dan fungsi berguna untuk meningkatkan readability, modularity, dan reusability program. Prinsip rekursif berkaitan erat dengan induksi matematika, misalnya pada perhitungan pangkat 2 yang bernilai 1 saat x = 0 dan 2 * f(x - 1) saat x > 0. Jika dijalankan dengan x = 4, pemanggilan fungsi akan terus bersarang sampai mencapai kondisi berhenti, lalu hasilnya dihitung mundur sehingga menghasilkan 16.

### B. Kriteria dan Kekurangan Rekursif <br>

Sub program rekursif harus memiliki kondisi khusus yang menghentikan pemanggilan dirinya, serta pemanggilan diri sendiri yang dilakukan ketika kondisi khusus belum terpenuhi. Rekursif cocok untuk masalah yang langkah penyelesaiannya terpola dan membuat program lebih singkat dan mudah dipahami. Namun, rekursif membutuhkan memori dan waktu lebih banyak untuk menyimpan dan menangani activation record serta variabel lokal. Karena itu, rekursif sebaiknya dipakai hanya jika penyelesaian iteratif sulit dilakukan, efisiensinya sudah memadai, atau kejelasan logika lebih penting daripada efisiensi.

### C. Contoh Fungsi Rekursif <br>

Contoh fungsi rekursif pada modul adalah perhitungan pangkat dan faktorial. Pada fungsi pangkat, jika y bernilai 1 maka fungsi mengembalikan x, sedangkan jika tidak maka fungsi mengembalikan x * pangkat(x, y-1). Pada fungsi faktorial, nilai a = 0 atau a = 1 menjadi kondisi berhenti yang mengembalikan 1, sedangkan untuk a > 1 fungsi mengembalikan a * faktorial(a-1). Kedua contoh ini menunjukkan pola umum rekursif, yaitu satu kondisi berhenti dan satu pemanggilan diri dengan parameter yang semakin kecil.

### D. Konsep Tree <br>

Tree adalah struktur data non-linear yang digambarkan sebagai graph tak berarah, terhubung, dan tidak mengandung sirkuit. Hal ini berbeda dari list, stack, dan queue yang merupakan struktur data linear. Sebuah tree T bisa kosong (empty tree), hanya memiliki satu node tanpa pendahulu yang disebut akar (root), dan semua node lainnya hanya memiliki satu node pendahulu.

### E. Terminologi Tree <br>

Node yang berada tepat di bawah sebuah node disebut anak (child), dan node di atasnya disebut orangtua (parent), sedangkan node yang memiliki orangtua yang sama disebut saudara kandung (sibling). Lintasan (path) adalah urutan node dari satu node ke node lainnya, dan panjang lintasannya dihitung dari jumlah sambungan antar node. Derajat (degree) sebuah node adalah jumlah anaknya, dan derajat terbesar dari semua node menjadi derajat tree tersebut. Node tanpa anak disebut daun (leaf), node yang memiliki anak disebut simpul dalam (internal node), dan tinggi (height) menunjukkan jumlah maksimum node pada sebuah cabang tree.

### F. Jenis-Jenis Tree <br>

Ordered tree adalah pohon yang urutan anak-anaknya dianggap penting. Binary tree adalah tree yang setiap node-nya memiliki maksimum 2 anak tanpa pengecualian. Variasinya antara lain complete binary tree yang setiap levelnya terisi penuh kecuali level terakhir, extended binary tree yang setiap node-nya memiliki tepat 0 atau 2 anak, serta binary search tree (BST) yang anak kirinya lebih kecil dan anak kanannya lebih besar dari parent. Selain itu ada AVL tree, yaitu BST dengan selisih tinggi subtree kiri dan kanan maksimum 1, dan heap tree, yaitu complete binary tree yang terbagi menjadi minimum heap (parent selalu lebih kecil dari anaknya) dan maximum heap (parent selalu lebih besar dari anaknya).

### G. Operasi Insert pada Binary Search Tree <br>

Insert pada BST dilakukan dengan membandingkan nilai baru dengan node yang sedang ditunjuk. Jika nilainya lebih kecil, node disisipkan pada left subtree, dan jika lebih besar, node disisipkan pada right subtree. Proses ini dilakukan secara rekursif sampai ditemukan posisi yang kosong (Nil), lalu node baru dibuat dengan fungsi newNode dan dipasang di posisi tersebut. Jika nilai yang dimasukkan sudah ada di dalam tree, tidak ada node baru yang ditambahkan.

### H. Operasi Update dan Search <br>

Update dilakukan dengan mengubah nilai sebuah node. Jika setelah diubah posisi node tidak lagi memenuhi aturan BST, maka dilakukan proses regenerasi agar tree tetap memenuhi kriteria BST. Pada operasi search, pointer dimulai dari root dan nilai yang dicari dibandingkan dengan nilai node saat itu. Jika nilai yang dicari lebih kecil, pointer pindah ke anak kiri, dan jika lebih besar, pointer pindah ke anak kanan. Pencarian berhenti saat nilai ditemukan atau pointer menunjuk Nil.

### I. Operasi Delete <br>

Penghapusan node pada BST dibedakan menjadi tiga kasus. Jika node adalah leaf, node langsung dihapus tanpa modifikasi lain. Jika node memiliki satu anak, anak tersebut menggantikan posisi parent yang dihapus. Jika node memiliki dua anak, node pengganti diambil dari left subtree yaitu node paling kanan (nilai terbesar), atau dari right subtree yaitu node paling kiri (nilai terkecil).

### J. Most-Left dan Most-Right <br>

Most-left adalah node yang berada paling kiri dalam tree. Pada BST, node ini merupakan node dengan nilai terkecil dan ditemukan dengan mengikuti anak kiri dari root sampai node yang tidak punya anak kiri lagi. Sebaliknya, most-right adalah node paling kanan yang merupakan node dengan nilai terbesar, ditemukan dengan mengikuti anak kanan dari root sampai node yang tidak punya anak kanan lagi. Kedua operasi ini berguna, misalnya untuk menentukan node pengganti pada proses delete.

### K. Traversal pada Binary Tree <br>

Traversal adalah proses mengunjungi seluruh node pada tree dengan urutan tertentu. Pada pre-order, urutannya adalah root, subtree kiri, lalu subtree kanan. Pada in-order, urutannya adalah subtree kiri, root, lalu subtree kanan, dan pada post-order urutannya adalah subtree kiri, subtree kanan, lalu root. Pada BST, traversal in-order menghasilkan data yang terurut dari kecil ke besar.

### L. ADT Tree <br>

ADT tree dengan representasi list linear disimpan dalam file *.h yang berisi deklarasi tipe dan prototype primitif, serta file *.cpp yang berisi implementasinya. Node pada tree terdiri dari info, serta pointer left dan right yang menunjuk ke anak kiri dan anak kanan. Primitif yang tersedia antara lain EmptyTree, CreateTree, alokasi, Dealokasi, createElemen, findElmBinTree, InsertBinTree, DelBinTree, akar, PreOrder, InOrder, dan PostOrder. Pemisahan file ini membuat program lebih rapi dan mudah digunakan ulang.

### M. Penerapan pada Latihan Modul <br>

Latihan pertama membuat ADT Binary Search Tree dengan linked list pada file bstree.h dan bstree.cpp, yang berisi fungsi alokasi, prosedur insertNode, fungsi findNode, dan prosedur printInorder. Hasilnya diuji pada main.cpp dengan memasukkan beberapa nilai dan menampilkannya secara in-order. Latihan kedua membuat fungsi rekursif hitungJumlahNode untuk menghitung banyak node, hitungTotalInfo untuk menjumlahkan seluruh info, dan hitungKedalaman untuk mencari kedalaman maksimal tree. Latihan ketiga menampilkan isi tree secara pre-order dan post-order berdasarkan ilustrasi tree yang diberikan.

## Guided 1

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct Node {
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
void preorder(BinTree tree);
void inorder(BinTree tree);
void postorder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deletetree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```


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


### 3. main.cpp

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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
            if (isEmpty(tree) == true)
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
### Output guided 1 :

##### Output 1

![Screenshot Output Unguided 1_1]
Program ini adalah implementasi Binary Search Tree (BST) dengan linked list dalam C++ yang terdiri dari `bst.h` (deklarasi struct node dan prototype), `bst.cpp` (isi fungsi), dan `main.cpp` (menu interaktif). Fitur yang tersedia meliputi insert tanpa duplikat, search beserta parent, sibling, dan child, traversal pre-order, in-order, dan post-order, delete node, mostLeft dan mostRight, hapus seluruh tree, serta size dan height. Kode ini kemungkinan belum bisa dikompilasi karena `typedef struct BST *node` seharusnya `struct Node` dan nama fungsi di header berbeda huruf besar-kecilnya dengan di `.cpp`.


## Unguided
## soal1

### 1. bstree.h
```C++

#ifndef BSTREE_H
#define BSTREE_H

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
void printPreorder(address root);
void printPostorder(address root);

int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif
```
### 2. bstree.cpp

```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;

    address root2 = Nil;
    insertNode(root2, 6);
    insertNode(root2, 4);
    insertNode(root2, 7);
    insertNode(root2, 2);
    insertNode(root2, 5);
    insertNode(root2, 1);
    insertNode(root2, 3);

    cout << "\npre-order : ";
    printPreorder(root2);
    cout << "\npost-order : ";
    printPostorder(root2);
    cout << endl;

    return 0;
}
```

### 3. main.cpp
```C++

#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;

    address root2 = Nil;
    insertNode(root2, 6);
    insertNode(root2, 4);
    insertNode(root2, 7);
    insertNode(root2, 2);
    insertNode(root2, 5);
    insertNode(root2, 1);
    insertNode(root2, 3);

    cout << "\npre-order : ";
    printPreorder(root2);
    cout << "\npost-order : ";
    printPostorder(root2);
    cout << endl;

    return 0;
}

```
### Output Unguided 1 :

##### Output 1

![Screenshot Output Unguided 1_1](https://github.com/AlifRizki30/109082530004_ALIF-RIZKI-PANGESTU_struktur-data/blob/main/MODUL10/OUTPUT/output.png)

Program ini adalah implementasi Binary Search Tree (BST) dengan linked list dalam C++ yang terdiri dari `bstree.h` (struct `Node` dan prototype fungsi), `bstree.cpp`, dan `main.cpp`. Fungsinya mencakup insert, find, traversal in-order, pre-order, dan post-order, serta penghitungan jumlah node, total info, dan kedalaman. Pada `main.cpp`, tree pertama (1, 2, 6, 4, 5, 3, 6, 7) menghasilkan kedalaman 5, jumlah node 7, dan total 28, dengan nilai 6 kedua tidak ditambahkan karena duplikat. Tree kedua (6, 4, 7, 2, 5, 1, 3) ditampilkan secara pre-order dan post-order. Namun, isi `bstree.cpp` sama persis dengan `main.cpp`, sehingga definisi fungsinya belum ada dan program tidak bisa dikompilasi.

## Kesimpulan

## Kesimpulan

Dari modul dan praktikum ini dapat disimpulkan bahwa rekursif sangat cocok untuk struktur data tree, karena setiap subtree berbentuk sama dengan tree induknya, sehingga operasi seperti insert, search, delete, traversal, size, dan height cukup dibuat dengan satu kondisi berhenti (node bernilai Nil) dan pemanggilan diri pada subtree kiri atau kanan. Binary Search Tree menjaga data tetap terurut sehingga traversal in-order menghasilkan data dari kecil ke besar, dan operasi delete dibedakan menjadi kasus leaf, satu anak, dan dua anak agar sifat BST tetap terjaga. Pemisahan kode ke dalam file `.h`, `.cpp`, dan `main.cpp` membuat program lebih rapi dan mudah digunakan ulang, dengan syarat nama tipe dan fungsi di header konsisten dengan implementasinya.

## Referensi

Laboratorium Informatika, Fakultas Informatika, Telkom University. Modul 10: Tree (Bagian Pertama), Praktikum Struktur Data.
Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). Introduction to Algorithms (4th ed.). MIT Press.
Weiss, M. A. (2013). Data Structures and Algorithm Analysis in C++ (4th ed.). Pearson.