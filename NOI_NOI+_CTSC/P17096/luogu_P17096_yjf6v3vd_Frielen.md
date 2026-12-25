# 闲话

你说的对但是我场上没看到这题痛失一个场切。。。~~然鹅赛后写了 $2$ 个小时。~~

# 正文

注意到题目里求的是**本质不同**的染色方案，于是我们考虑 Pólya 定理。

对于置换群，容易想到对 $30$ 个面做标号，把题目里提到的转棱，翻转，旋转三种操作作为对标号集合的置换，然后让三个操作复合形成置换群。这样就可以上 Pólya 了。

为了说明方便，我们使用如下的标号方式：
![](https://cdn.luogu.com.cn/upload/image_hosting/jj67b18q.png)

其中 $4$ 个 $1 \times 3 \times 3$ 的从 $19$ 开始逆时针标号。

然而这个置换群并没有什么很强的性质，可以让我们比较形式化的把所有可行的置换和置换环列出来，所以我们考虑从这个群的大小入手。

粗略的估计一下，在一个置换的作用中，$4$ 个角块，$4$ 个棱块至多有 $4! \times 4!$ 种排列方法，每个块的上下可能翻转，所以至多有 $(4!)^2 \times 2^9=294912$ 个不同置换。也就是说置换数量是在可枚举范围内的。因此，我们从 $3$ 个基础操作出发做 bfs，尝试将所有置换搜出来。

## 翻转

我们以前方的面为轴翻转。此时，左右两面各自翻转，上下两面绕与前方面所交棱翻转后互换，前后两面互换。具体如下：

```cpp
#define s(x,y) swap(a.a[x],a.a[y])
struct Node{
	int a[S+1];
	Node(){memset(a,0,sizeof(a));}
	friend bool operator <(Node a,Node b){
		for(int i=1;i<=S;i++){
			if(a.a[i]<b.a[i]) return 1;
			if(a.a[i]>b.a[i]) return 0;
		}
		return 0;
	}
	friend bool operator ==(Node a,Node b){
		for(int i=1;i<=S;i++) if(a.a[i]!=b.a[i]) return 0;
		return 1;
	}
};
void swp(vector<int> a,vector<int> b,Node &x){
	Node s=x;
	for(int i=0;i<(int)a.size();i++) x.a[a[i]]=s.a[b[i]];
}
Node rev(Node a){
	swp({1,2,3,16,17,18},{16,17,18,1,2,3},a);
	swp({4,5,6,13,14,15},{13,14,15,4,5,6},a);
	swp({7,8,9,10,11,12},{10,11,12,7,8,9},a);
	s(19,27),s(20,26),s(21,25),s(22,24),s(28,30);
	return a;
}
```

## 旋转

我们顺时针旋转 $90$ 度。此时上下两面各顺时针旋转 $90$ 度，前，左，后，右四个面按顺序轮换，面内相对大小不发生改变。具体如下：

```cpp
#define s(x,y) swap(a.a[x],a.a[y])
struct Node{
	int a[S+1];
	Node(){memset(a,0,sizeof(a));}
	friend bool operator <(Node a,Node b){
		for(int i=1;i<=S;i++){
			if(a.a[i]<b.a[i]) return 1;
			if(a.a[i]>b.a[i]) return 0;
		}
		return 0;
	}
	friend bool operator ==(Node a,Node b){
		for(int i=1;i<=S;i++) if(a.a[i]!=b.a[i]) return 0;
		return 1;
	}
};
void swp(vector<int> a,vector<int> b,Node &x){
	Node s=x;
	for(int i=0;i<(int)a.size();i++) x.a[a[i]]=s.a[b[i]];
}
Node rota(Node a){
	swp({1,3,7,9},{7,1,9,3},a),swp({2,4,6,8},{4,8,2,6},a);
	swp({10,12,16,18},{16,10,18,12},a),swp({11,13,15,17},{13,17,11,15},a);
	swp({19,28,25,22},{22,19,28,25},a),swp({20,29,26,23},{23,20,29,26},a),swp({21,30,27,24},{24,21,30,27},a);
	return a;
}
```

## 转棱

我们旋转后方的面所在的棱（由于其他棱可以通过整体旋转归为这类情况，故只需实现此情况）。将这个 $1 \times 3 \times 3$ 的棱拿出，则该棱后方的面翻转，上下两面各自翻转后互换，左右两面互换。具体如下：

```cpp
#define s(x,y) swap(a.a[x],a.a[y])
struct Node{
	int a[S+1];
	Node(){memset(a,0,sizeof(a));}
	friend bool operator <(Node a,Node b){
		for(int i=1;i<=S;i++){
			if(a.a[i]<b.a[i]) return 1;
			if(a.a[i]>b.a[i]) return 0;
		}
		return 0;
	}
	friend bool operator ==(Node a,Node b){
		for(int i=1;i<=S;i++) if(a.a[i]!=b.a[i]) return 0;
		return 1;
	}
};
Node rotl(Node a){
	s(3,18),s(6,15),s(9,12);
	s(21,25),s(22,24);
	return a;
}
```

随后就可以 bfs 了。搜出来事实上只有 $1536$ 个不同的置换，因此就可以暴力求每个置换的置换环数量来计算了。

由于标号只有 $30$ 个，所以 Pólya 的式子是一个最高项幂为 $30$ 的多项式，可以直接把这个多项式预处理出来，计算时将 $n$ 带入即可。

在计算时，我们要计算 $1/|G|$（$|G|$ 为群大小），但是 $|G|$ 可能没有逆元，那咋办？

我们知道 $x \bmod y=k$，则 $xt \bmod pt=kt$，所以直接计算分母 $\bmod P|G|$ 的结果，再将答案除以 $|G|$ 即可。于是做完了。

时间复杂度为 $O(|G|\log |G|S+TS\log S)$，其中 $|G|$ 是置换群大小，$S$ 是标号数量。

# 代码

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define int long long
#define s(x,y) swap(a.a[x],a.a[y])
using namespace std;
const int N=2e6+9,S=30;
struct Node{
	int a[S+1];
	Node(){memset(a,0,sizeof(a));}
	friend bool operator <(Node a,Node b){
		for(int i=1;i<=S;i++){
			if(a.a[i]<b.a[i]) return 1;
			if(a.a[i]>b.a[i]) return 0;
		}
		return 0;
	}
	friend bool operator ==(Node a,Node b){
		for(int i=1;i<=S;i++) if(a.a[i]!=b.a[i]) return 0;
		return 1;
	}
};
void swp(vector<int> a,vector<int> b,Node &x){
	Node s=x;
	for(int i=0;i<(int)a.size();i++) x.a[a[i]]=s.a[b[i]];
}
Node rota(Node a){
	swp({1,3,7,9},{7,1,9,3},a),swp({2,4,6,8},{4,8,2,6},a);
	swp({10,12,16,18},{16,10,18,12},a),swp({11,13,15,17},{13,17,11,15},a);
	swp({19,28,25,22},{22,19,28,25},a),swp({20,29,26,23},{23,20,29,26},a),swp({21,30,27,24},{24,21,30,27},a);
	return a;
}
Node rev(Node a){
	swp({1,2,3,16,17,18},{16,17,18,1,2,3},a);
	swp({4,5,6,13,14,15},{13,14,15,4,5,6},a);
	swp({7,8,9,10,11,12},{10,11,12,7,8,9},a);
	s(19,27),s(20,26),s(21,25),s(22,24),s(28,30);
	return a;
}
Node rotl(Node a){
	s(3,18),s(6,15),s(9,12);
	s(21,25),s(22,24);
	return a;
}
queue<Node>q;
set<Node>s;
int sz;
bool check(Node a){
	auto it=s.find(a);
	if(it==s.end()) return 0;
	return 1;
}
void bfs(){
	Node st;
	for(int i=1;i<=S;i++) st.a[i]=i;
	q.push(st);
	while(!q.empty()){
		Node x=q.front();
		q.pop();
		if(check(x)) continue;
		s.insert(x);
		if(!check(rota(x))) q.push(rota(x));
		if(!check(rotl(x))) q.push(rotl(x));
		if(!check(rev(x))) q.push(rev(x));
	}
	sz=s.size();
}
int Mul(__int128 x,__int128 y,int mod){
	return x*y%mod;
}
int qpow(int x,int p,int mod){
	int res=1;
	while(p){
		if(p&1) res=Mul(res,x,mod);
		x=Mul(x,x,mod),p>>=1;
	}
	return res;
}
bool vis[S+1];
int qry(Node x){
	memset(vis,0,sizeof(vis));
	int res=0;
	for(int i=1;i<=S;i++){
		if(vis[i]) continue;
		res++;
		int now=i;
		while(!vis[now]) vis[now]=1,now=x.a[now];
	}
	return res;
}
int cnt[S+1];
void prework(){
	bfs();
	for(auto i:s) cnt[qry(i)]++;
}
int T,n,p;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	prework();
	cin>>T;
	while(T--){
		cin>>n>>p;
		int ans=0;
		for(int i=1;i<=S;i++) ans=(ans+qpow(n,i,p*sz)*cnt[i]%(p*sz))%(p*sz);
		cout<<ans/sz<<"\n";
	}
	return 0;
}

```
