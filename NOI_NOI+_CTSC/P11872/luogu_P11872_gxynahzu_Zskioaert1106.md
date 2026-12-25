## 关于 01-Trie 的低位优先建立、维护全局加 $1$、单点修改与全局异或和

### 题意简述

给出序列 $a_1 \sim a_n$，要求设计与 $O(n \log n)$ 同阶的算法，支持以下三种操作：

- 给 $a_1 \sim a_n$ 都自增 $1$；

- 将某个 $a_x$ 修改为 $p$；

- 查询 $a_1 \sim a_n$ 异或起来的结果。

### 前置知识：01-Trie

01-Trie 就是将一个二进制数视为一个 $01$ 序列，在一个字符集为 $\{0,1\}$ 的字典树上进行存储。因此，设其存储的数值域为 $A$，则 01-Trie 的树高为 $\log_2 A$。

高位优先的 01-Trie 更为常见，即：将二进制下的最高位视为序列的首位，从高到低存储。这样的字典树低位位权严格大于高位，因此可以贪心维护全局异或下的最大值。

### 做法详解：全局加 $1$ 操作

如果需要支持本题这样的**全局加**操作，则涉及到进位，高位优先的 01-Trie 不适用。因此，我们考虑建立低位优先的 01-Trie。

我们模拟 $k$ 进制下加 $1$、进位的过程，发现是：$0 \leqslant i < k$ 的所有 $i$ 都变成 $i+1$，$k$ 变成 $0$ 并对下一位进位。表现在二进制下，我们只需将 $0,1$ 孩子交换，并递归对 $0$ 孩子进行加 $1$ 操作即可。

由于每层仅会产生一个新递归，因此该操作的时间复杂度为 $O(\log A)$。

### 做法详解：全局异或和

我们设 01-Trie 中某一个点 $x$，它的子树内所有数的异或和（由于我们不知道低于该层的值，所以只看高于该层的部分）为 $val_x$。

- 如果它有 $0$ 孩子，则它自己的 $val$ 肯定得异或上这个孩子的 $val$；

- 如果它有 $1$ 孩子，则它自己的 $val$ 肯定得异或上这个孩子的 $val$；

- 如果它有 $1$ 孩子，则 $1$ 子树里每个数会为它这一位的贡献异或上 $1$，所以如果 $1$ 子树里恰有奇数个数，相异或后本位是 $1$，于是末尾新位为 $1$。

我们可以用 pushup 的方法来更新，每次只更新修改到的位，函数本身是 $O(1)$ 的，于是单次修改为 $O(\log A)$。

### 做法详解：全局加 $1$ 下的单点修改

单点修改可以拆分成两个操作：在 01-Trie 中删除原来的值，和插入新的值。

由于有全局加的操作，我们维护一个全局的标记表示全局加了多少。删除 $a_x$ 等同于删除原 $a_x + tag$，然后更新原 $a_x \leftarrow p - tag$，并插入新 $a_x + tag = p$。

插入删除都是基础操作，所以这个的时间复杂度也是 $O(\log A)$。

然后我们就做完了，理论上你可以举一反三去切[紫题](https://www.luogu.com.cn/problem/AT_agc044_c)了。

### 代码实现

```cpp
#include<iostream>
using namespace std;
const int N=100005*21;
int n,m,tag,a[N],trie[N][2],pre[N],siz[N],val[N],tot;
void pushup(int x){
	val[x]=0;
	if(trie[x][0])val[x]^=val[trie[x][0]];
	if(trie[x][1])val[x]^=val[trie[x][1]];
	val[x]<<=1;
	if(trie[x][1]&&(siz[trie[x][1]]&1))val[x]|=1;
}
void insert(int s){
	int x=0;
	for(int i=0;i<=20;i++){
		bool j=(s>>i&1);
		if(!trie[x][j])trie[x][j]=++tot,pre[tot]=x;
		x=trie[x][j];
		++siz[x];
	}
	while(x){
		x=pre[x];
		pushup(x);
	}
}
void erase(int s){
	int x=0;
	for(int i=0;i<=20;i++){
		x=trie[x][s>>i&1];
		--siz[x];
	}
	while(x){
		x=pre[x];
		pushup(x);
	}
}
void add(int x){
	swap(trie[x][0],trie[x][1]);
	if(trie[x][0])add(trie[x][0]);
	pushup(x);
}
int main(){
	cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        insert(a[i]);
    }
    while(m--){
        int op;
        cin>>op;
        if(!op){
            int x,p;
            cin>>x>>p;
            erase(a[x]+tag);
            a[x]=p-tag;
            insert(p);
        }
        else if(op==1){
            ++tag;
            add(0);
        }
        else cout<<val[0]<<'\n';
    }
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/241699228)。
