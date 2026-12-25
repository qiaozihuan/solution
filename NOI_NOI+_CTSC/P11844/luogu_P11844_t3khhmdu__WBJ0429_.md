## 思路
由于 $N=16$ ，我们不难想到是状压。但是如果建正图，设当前有一堆朋友，称为集合 $S$ ，那么就要满足命题 $∀s_1∈S,∃s_2∈S,s_1$ 与 $s_2$ 是朋友。

但是这样却不好做。因为我们不好判断删或加的边是不是有用的。

考虑**正难则反**，建一个反图，那么就应满足否命题 $∀s_1∈S,∀s_2∈S,s_1$ 与 $s_2$ 是朋友。

这不就是团的定义吗？

那就好做了。我们定义 $dp_i$ 表示在集合 $i$ 的状态下，满足他们互相是朋友的最小花费数。

显然需要枚举子集。我们又发现：其实转移时不用考虑增反图边的情况了，因为总会有另外一种情况的减反图边与其一样。

那么时间复杂度为 $O(3^n*n^2)$ 。等等，超时了！

## 优化
直接预处理两两状态集合之间的边数？空间复杂度 $(2^n*2^n)$ ，又超空间了！

我们只能这样预处理了：定义 $num_i$ 表示在 $i$ 这个集合状态下的边数。那么用现在的状态的边数减去两个子集的边数就是两个子集之间的边数了。

## code
```
#include<bits/stdc++.h>
#include<chrono>
#define int long long
using namespace std;
char *p1,*p2,buf[1<<20],out_buf[1<<20],*p_out=out_buf;
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
inline int read(){int x=0,f=1;char ch=nc();while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=nc();}while(ch>=48&&ch<=57){x=(x<<3)+(x<<1)+(ch^48);ch=nc();}return x*f;}
inline void read_str(string&s){s.clear();char ch=nc();while(ch==' '||ch=='\n'){ch=nc();}while(ch!=' '&&ch!='\n'&&ch!=EOF){s.push_back(ch);ch=nc();}}
inline void write(int x){if(x<0){*p_out++='-';x=-x;}if(x>9){write(x/10);}*p_out++=x%10+'0';}
inline void putch(char c){*p_out++=c;}
inline void flush_out(){fwrite(out_buf,1,p_out-out_buf,stdout);p_out=out_buf;}
const int mod=998244353;
//const int mod=1e9+7;
default_random_engine
rng(chrono::system_clock::now().time_since_epoch().count());
struct pairhash{size_t operator()(const pair<int,int>&p)const{return (size_t)p.first*mod+p.second;}};
inline void random_shuffle(vector<int>&V){shuffle(V.begin(),V.end(),rng);}
const int N=16;
const int INF=mod;
int n,m,dp[1<<N],num[1<<N];
unordered_map<pair<int,int>,bool,pairhash>v;
unordered_map<pair<int,int>,bool,pairhash>e;
inline void get_sub(int x){
	int h=__builtin_popcount(x);
	dp[x]=min(dp[x],(h-1)*h/2-num[x]);
	dp[x]=min(dp[x],num[x]);
	for(int sub=(x-1)&x;sub;sub=(sub-1)&x){
		dp[x]=min(dp[x],dp[sub]+dp[x-sub]+num[x]-num[sub]-num[x-sub]);
	}
}
inline unordered_map<int,bool>calc(int x){
	unordered_map<int,bool>q;
	int cnt=0;
	while(x){
		if(x&1){
			q[cnt]=1;
		}
		x>>=1;
		cnt++;
	}
	return q;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	mt19937 myrand(chrono::system_clock::now().time_since_epoch().count());
	n=read(),m=read();
	for(int i=1;i<=m;i++){
		int a=read(),b=read();
		a--,b--;
		v[{a,b}]=v[{b,a}]=1;
	}
	for(int i=0;i<n;i++){
		for(int j=i+1;j<n;j++){
			if(!v.count({i,j})){
				e[{i,j}]=e[{j,i}]=1; 
			}
		}
	}
	for(int i=0;i<(1<<n);i++){
		unordered_map<int,bool>rec=calc(i); 
		for(int j=0;j<n;j++){
			if(!rec.count(j))continue;
			for(int k=j+1;k<n;k++){
				if(!rec.count(k))continue;
				if(!e.count({j,k}))continue;
				num[i]++;
			}
		}
	}
	for(int i=1;i<(1<<n);i++){
		dp[i]=INF;
	}
	for(int i=1;i<(1<<n);i*=2){
		dp[i]=0;
	}
	for(int i=2;i<(1<<n);i++){
		get_sub(i);
	}
	write(dp[(1<<n)-1]);
	flush_out();
}
```
## 后言
~~我不知道咋想的，这么小还用unordered_map~~。但还好过了。
