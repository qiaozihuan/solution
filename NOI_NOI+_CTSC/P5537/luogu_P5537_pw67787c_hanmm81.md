# 题面

给定一个有根树和一个操作序列 $a$。

现有两个操作：

1. `1 x l r` 从节点 $x$ 出发，遍历 $a_l\sim a_r$，每次从当前节点向编号第 $a_i$ 小的儿子节点走，直到当前节点没有编号第 $a_i$ 小的儿子节点或 $a_l\sim a_r$ 已经遍历完为止，然后输出当前节点编号。
2. `2 t k` 将序列第 $t$ 个数 $a_x$ 修改为 $k$。

# 思路

首先，我们很容易想到二分操作序列执行到了哪儿，这样的话我们就需要快速求一个节点的指定的 $x$ 重孙。那么该如何求呢？

我们知道，像二叉堆和线段树之类的二叉树用 $2x$ 和 $2x+1$ 的方式存 $x$ 点的左右节点，而且这种方法也可以实现快速求指定的 $x$ 重孙。

我们就可以把这个运用到这道题上

以样例为例：

![样例构成的树](https://cdn.luogu.com.cn/upload/image_hosting/6xb1dk6k.png)

我们按照上面的方法标号：

![样例构成的被重新编号的树](https://cdn.luogu.com.cn/upload/image_hosting/pmm0besu.png)

我们如果从点 $1$ 开始按 $a_1\sim a_2(a_1=1,a_2=2)$ 移动就相当于到新编号为 $1\times2^2+(01)_2$ 的点，即原来编号为 $4$ 的点。

于是我们再把这个推广到 $k$ 叉树上，若 $fa$ 为节点的父亲，$rk_x$ 为节点 $x$ 在兄弟中编号排第几，那么节点 $x$ 新的编号为 

$$fa\times k+rk_x-1$$

若原来点新编号为 $x$，移动后到达的点新编号即为：

$$x\times k^{r-l+1} + \sum^r_{i=l}(a_i-1)\times k^{r-l+1}$$

但这里 $k$ 可能很大（如菊花图 $k=n-1$）且这里值可能会很大（比如一条链）我们于是可以想到哈希，然后把 $k$ 设成大质数即可。

我们用线段树维护一下 $\sum\limits^r_{i=l}(a_i-1)\times k^{r-l+1}$ ，再用 `std::map` 维护一下新编号对应的原编号这道题就做完了。

时间复杂度 $\mathcal{O}(q \log^2m)$。

# 代码（附赠数据生成器）

~~码风神奇，不建议研读，仅供对拍。~~

```c++
#include <bits/stdc++.h>
#define int long long
#define ull unsigned long long

//乖孩子千万不要学我
#define hash Hash 
#define pow Pow
 
#define maxn 500005
#define p 19491001
using namespace std;

//基础设置
ull pow[maxn];
int n,m,q,x,y;
int opt,l,r,mid,ans,pos;

//树的设置
unordered_map<ull,int> hashToId;
vector<int> v[maxn];
ull hash[maxn];
int rt,rk;
void initHash(int x,int fa,ull nowHash){//初始化哈希 
	hashToId[hash[x]=nowHash] = x;
	int rk = 0; 
	for (int i : v[x]){
		if (i == fa) continue;
		++rk,initHash(i,x,(nowHash*p+rk-1));
	}
}
void initPow(){
	pow[0] = 1;
	for (int i = 1;i <= m;i++) pow[i] = pow[i-1]*p;
}

//线段树设置 
ull tree[maxn<<2];
int treeSiz,len[maxn<<2];
void initTree(){//初始化zkw线段树和区间长度 
	for (treeSiz = 1;treeSiz <= m+1;treeSiz <<= 1);
	for (int i = 1;i <= m;i++){
		for (int j = i+treeSiz;j;j >>= 1) len[j]++;
	}
}
void update(int x,ull y){//单点修改 
	for (tree[treeSiz+x] = y,x = (treeSiz+x)>>1;x;x >>= 1)
		tree[x] = tree[x<<1]*pow[len[x<<1]]+tree[x<<1|1];
}
ull find(int l,int r){//区间查询 
	if (l > r) return 0;
	ull hashL,hashR;
	int lenL,lenR;
	hashL = hashR = lenL = lenR = 0; 
	for (l = l+treeSiz-1,r = r+treeSiz+1;l^r^1;l >>= 1,r >>= 1){
		if (~l&1) hashL = hashL*pow[len[l^1]]+tree[l^1],lenL += len[l^1];
		if (r&1) hashR = tree[r^1]*pow[lenR]+hashR,lenR += len[r^1];
		//这里一定要注意顺序，不要写成：
		//hashL = tree[l^1]*pow[lenL]+hashL or hashR = hashR*pow[len[r^1]]+tree[r^1]
	}
	return hashL*pow[lenR]+hashR;
}

//主函数 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> q;
	for (int i = 1;i <= n;i++){
		cin >> x;
		if (x == 0) rt = i;
		else v[x].push_back(i),v[i].push_back(x);
	}
	for (int i = 1;i <= n;i++) sort(v[i].begin(),v[i].end());
	initTree(),initPow(),initHash(rt,0,1);
	for (int i = 1;i <= m;i++) cin >> x,update(i,x-1);
	while (q--){
		cin >> opt;
		if (opt == 1){
			//乖孩子也千万不要学我这样子 
			cin >> x >> l >> r,ans = l-1,pos = l;
			while (l <= r){
				mid = l + ((r - l) >> 1);
				if (hashToId.count(hash[x]*pow[mid-pos+1]+find(pos,mid))) ans = mid,l = mid + 1;
				else r = mid - 1;
			}
			cout << hashToId[hash[x]*pow[ans-pos+1]+find(pos,ans)] << '\n';
		}else{
			cin >> x >> y;
			update(x,y-1);
		} 
	}
	return 0;
} 
```

数据生成器：

```c++
#include <bits/stdc++.h>
#define dataRange 10000//数据范围
using namespace std;
int n,m,q,rt,x,maxIn,opt,l,fa[dataRange+5];
vector<int> v[dataRange+5];
int find(int x){
	return (fa[x] == x ? x : fa[x] = find(fa[x]));
}
signed main(){
	srand(time(0));
	n = dataRange,m = dataRange,q = dataRange;
	rt = rand()%n+1;
	cout << n << " " << m << " " << q << "\n";
	for (int i = 1;i <= n;i++) fa[i] = i; 
	for (int i = 1;i <= n;i++){
		if (rt == i){
			cout << 0 << " ";
			continue;
		}
		x = rand()%n+1;
		while (find(x) == find(i)) x = rand()%n+1;
		cout << x << " ",fa[find(x)] = find(i);
		v[x].push_back(i),v[i].push_back(x);
	}
	puts("");
	for (int i = 1;i <= n;i++) maxIn = max(maxIn,(int)v[i].size()-(i!=rt));
	for (int i = 1;i <= m;i++) cout << rand()%maxIn+1 << " ";
	puts("");
	for (int i = 1;i <= q;i++){
		cout << (opt=rand()%2+1) << " ";
		if (opt == 1) cout << rand()%n+1 << " " << (l=rand()%m+1) << " " << rand()%(m-l+1)+l << "\n";
		else cout << rand()%n+1 << " " << rand()%maxIn+1 << "\n";
	}
	return 0;
} 
```
