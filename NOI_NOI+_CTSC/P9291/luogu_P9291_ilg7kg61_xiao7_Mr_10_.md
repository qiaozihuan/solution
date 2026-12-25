## 前言

这到底是啥啊，俄罗斯人的脑子怎么长的。

## 正文

先考虑一个比较自然的做法。从 $n$ 到 $1$ 依次归位，当前要把位置 $p$ 上的数移到位置 $i$，就操作 $S(p,i)$。

因为这个数处于区间的第一个位置，所以它会被放进后半段，每次到 $i$ 的距离大约减半，总操作数为 $O(n\log n)$。

接下来的思路其实真的很不好想。

考虑 $S$ 的逆操作，它很类似鸽尾洗牌，具体而言序列会从：

$$
a_1,a_2,\ldots,a_m,b_1,b_2,\ldots,b_m
$$

变成：

$$
b_1,a_1,b_2,a_2,\ldots,b_m,a_m.
$$

如果序列长度是奇数，后面补一个 $b_{m+1}$ 就可以了。我们记这个逆操作为 $T(l,r)$。

问题变成从有序序列（单位排列）通过若干次 $T$ 构造出原排列。最后把所有操作的区间倒序输出，就得到了原问题的答案。

依然从右往左归位。当前要把输入排列中的 $a_i$ 放到位置 $i$，设它目前位于 $p$。

观察逆操作的性质：前半段第 $j$ 个数会**被放到**第 $2j$ 个位置。于是我们可以通过倍增跳跃：

- 如果 $2p\le i$，执行 $T(1,2p)$，这个数就会从位置 $p \to 2p$。
- 否则执行 $T(2p-i+1,i)$，让这个数恰好处于区间前半段的末尾，一次就跑到 $i$。

这样看起来还是每个数 $O(\log n)$ 次，但和上次不一样了。

原来是到终点的距离不断减半，现在是当前位置不断翻倍。也就是说，原来靠右的数可能仍然要移动很多次，现在后半段的数一次就能归位。

如果这个数的位置是均匀随机的，约有一半的位置需要一次，四分之一需要两次，八分之一需要三次，平均操作次数接近：

$$
n\sum_{k\ge1}\frac{k}{2^k}=2n
$$

于是随机情况下总操作数大约只有 $2n$。但是实际上这玩意并不随机，~~那卡了。~~

我们继续发扬人类智慧啊，既然序列不随机，那我们手动打乱不就可以了？先对序列做若干次随机操作，再进行上面的构造。这些随机操作也要记录下来，一起倒序输出。

实际可以先随机操作 $500$ 次，总操作数基本在 $2n+500$ 左右。为了保险起见，生成过程中如果超过次数限制，直接再做。（模拟赛中将 $k_0$ 调整到了 $8848$。）

但其实这并不代表均匀随机，只能说大多数情况下通常约为 $O(n^2)$，总之是一个毛子发扬智慧的题。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define ll __int128
#define mkp make_pair
mt19937_64 rnd(time(0));
const int N=3e3+5;
struct Point{
	int l,r;
};
vector <Point> wt;
int n,a[N],b[N],c[N],pos[N];
void add(int l,int r){
	wt.push_back((Point){l,r});int clen=(r-l+1)/2,len1=0,len2=0;
	for(int i = l;i <= l+clen-1;i++)b[++len1]=a[i];
	for(int i = l+clen;i <= r;i++)c[++len2]=a[i];
	for(int i = l,j=1,k=1;i <= r;i++){
		if((i-l)&1)a[i]=b[j++];
		else a[i]=c[k++];pos[a[i]]=i;
	}
}
signed main(){
	srand(time(0));
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;	
	for(int i = 1,x;i <= n;i++)cin >> x,a[x]=i;
	for(int i = 1;i <= n;i++)pos[a[i]]=i;
	for(int i = 1;i <= 500;i++){
		int l = rand()%n+1,r=rand()%n+1;
		if(l>r)swap(l,r);add(l,r);
	}
	for(int i = n;i >= 1;i--){
		if(pos[i]!=i){
			while(pos[i]*2<=i)add(1,pos[i]*2);
			if(pos[i]!=i)add(pos[i]*2-i+1,i);
		}
	}cout << wt.size() << "\n";
	for(int i = wt.size()-1;i >= 0;i--)cout << wt[i].l << " " << wt[i].r << "\n";
	return 0;
}
/*
a1,a2,...am,b1,b2...,bm
=>b1,a1,b2,a2....bm,am
完全等价令ai的位置变成2i，如果2i<=n 
当前位置在p,2p>n,归位到x
(2p-x+1,x) 
*/
```
