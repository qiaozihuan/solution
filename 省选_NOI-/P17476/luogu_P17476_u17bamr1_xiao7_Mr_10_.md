## 前言

此事[这里](https://www.luogu.com.cn/problem/P5537)早有记载。

## 正文

这一类问题有一个很经典的 trick：哈希。序列的哈希值和树上的点边信息同时处理，然后如果你可以快速算出目标哈希值，可以直接查表得到答案。

比如说这个题。固定位置 $i$，处理区间 $[i,R_{i}]$ 表示 $R_{i}$ 是第一个失配的位置。每次跳跃就看 $R_x$ 是否已经可以越过 $r$，否则跳越到 $R_x+1$。使用倍增可以将这个过程优化到 $O((m+q) \log m)$。

求这个 $R_i$ 可以二分一个 $mid$。我们知道需要从根开始根据 $[i,mid]$ 里的字符遍历的情况。根据上面说的，维护一下 $dis_u$ 表示根到 $u$ 的路径上字母的哈希值。同时维护序列的哈希值，检查该区间的哈希值是否存在就可以了，顺手可以记录点。

总时间复杂度 $O((m+q) \log m)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define ll __int128
#define mkp make_pair
mt19937_64 rnd(time(0));
const int N=1e5+5,mod1=998244353,mod2=1e9+7,bit=131;
struct Point{
	int v,val;
};
struct Hash{
	int hsh1,hsh2;
	bool operator<(const Hash &x)const{
		if(x.hsh1==hsh1)return hsh2<x.hsh2;
		return hsh1<x.hsh1;
	}
	bool operator==(const Hash &x)const{;
		return (hsh1==x.hsh1&&hsh2==x.hsh2);
	}
	Hash operator+(const int &x)const{
		return (Hash){(hsh1*bit+x)%mod1,(hsh2*bit+x)%mod2};
	}
}dis[N],a[N];string s;
int t,n,m,lg2[N],q,maxn=1e5,pow1[N],pow2[N],st[N][19];char ch;
vector <Point> e[N];
void init(){
	pow2[0]=pow1[0]=1;lg2[0]=-1;
	for(int i = 1;i <= maxn;i++){
		lg2[i]=lg2[i>>1]+1;
		pow1[i]=pow1[i-1]*bit%mod1;
		pow2[i]=pow2[i-1]*bit%mod2;
	}
}
int getc(Hash x){
	return x.hsh1*mod2+x.hsh2;
}
unordered_map<int,int> pos;
void dfs(int u){pos[getc(dis[u])]=u;
	for(auto it:e[u]){
		int v=it.v,val=it.val;
		dis[v]=dis[u]+val;dfs(v);
	}
}
Hash query(int l,int r){
	Hash val=a[r];
	val.hsh1=(val.hsh1-pow1[r-l+1]*a[l-1].hsh1%mod1+mod1)%mod1;
	val.hsh2=(val.hsh2-pow2[r-l+1]*a[l-1].hsh2%mod2+mod2)%mod2;return val;
}
void work(){
	cin >> n >> m >> q;pos.clear();
	for(int i = 0;i <= n;i++)e[i].clear();
	for(int i = 1,x;i <= n;i++){
		cin >> x >> ch;
		e[x].push_back((Point){i,ch-'a'+1});
	}cin >> s;s=" "+s;dfs(0);
	for(int i = 1;i <= m;i++)a[i]=a[i-1]+(s[i]-'a'+1);
	for(int i = 0;i <= 18;i++)st[m+1][i]=st[m+2][i]=m+1;
	for(int i = 1;i <= m;i++){
		int l = i,r = m,ans=m+1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(!pos.count(getc(query(i,mid)))){
				ans=mid;   
				r=mid-1;
			}else l =mid+1;
		}st[i][0]=ans;
	}
	for(int j = 1;j <= lg2[m];j++)
		for(int i = 1;i <= m;i++)
			st[i][j]=st[st[i][j-1]+1][j-1];
	for(int i = 1,l,r;i <= q;i++){
		cin >> l >> r;int nows,cnt = 0;
		for(int j = lg2[m];j >= 0;j--)
			if(st[l][j]<=r)
				cnt+=(1<<j),l=st[l][j]+1;
		if(l>r)nows=0;
		else nows=pos[getc(query(l,r))];
		cout << cnt << " " << nows << "\n";
	}
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> t;init(); 
	while(t--)work();
	return 0;
}
/*
对于点i计算出极长[i,R[i]]表示最短的匹配不了的，然后就计算是倍增。
这个东西有单调性，怎么求其实是可以直接哈希对应的。 
*/
```
