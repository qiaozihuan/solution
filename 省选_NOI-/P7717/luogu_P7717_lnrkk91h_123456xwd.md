按照题目的限制连边，$(x,y,z)$，构成若干个连通块。

每个连通块中取一个点作为根开始遍历，遍历到的每个点都有一个边权的异或和。

设这些和的集合为 $S$，相当于要找有多少个 $a \in[0,k]$，使得 $a\oplus x\in[0,k](x\in S)$。

考虑建立出 01-trie，然后在上面递归，设 $f(now,d,val)$ 表示当前在第 $now$ 个节点，处理到了第 $d$ 位，当前找出来的最大值为 $val$。

1. 为叶子节点，返回 $[val\le k]$。
2. 若有两个儿子，显然不论这里填写 $1$ 还是 $0$，都会造成最大值增加 $2^d$，递归两个子树即可。
3. 若只有一个儿子，设儿子为 $0$ 儿子，若 $val+2^d\le k$，代表若当前填写 $0$ 的话，剩下的选啥都可以（贡献 $2^{d}$ 的方案），若当前填写 $1$ 的话，继续处理 $0$ 儿子即可（$val\to val+2^d$）；否则当前位只能填写 $0$ 了。

时间为 $\mathcal{O}(n\log k)$。
```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define int long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=5e5+5,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;

int ch[N*31][2],tot=1;
void insert(int x){
	int u=1,tmp;
	for(int i=30;i>=0;i--){
		tmp=((x>>i)&1);
		if(!ch[u][tmp]) ch[u][tmp]=++tot;
		u=ch[u][tmp];
	}
}
int n,m,k;
vector<pii> G[N];
bool vis[N];
int dis[N];
void dfs(int u){
	vis[u]=1;insert(dis[u]);
	for(auto i : G[u]){
		int v=i.fi,w=i.se;
		if(vis[v]){//判断无解
			if(dis[v]^dis[u]^w){
				puts("0");
				exit(0);
			}
		}
		else{
			dis[v]=dis[u]^w;
			dfs(v);
		}
	}
}

int f(int now,int d,int val){
	if(d<0) return (val<=k);
	if(!ch[now][0]&&!ch[now][1]) return (val<=k);
	if(ch[now][0]&&ch[now][1]){
		val+=(1ll<<d);
		if(val>k) return 0;
		return (f(ch[now][0],d-1,val)+f(ch[now][1],d-1,val))%mod;
	} 
	int u=ch[now][0]|ch[now][1];
	if(val+(1ll<<d)<=k){
		val+=(1ll<<d);
		return ((1ll<<d)%mod+f(u,d-1,val))%mod;
	}
	return f(u,d-1,val);
}

signed main(){
	n=rd(),m=rd(),k=rd();
	for(int i=1;i<=m;i++){
		int u=rd(),v=rd(),w=rd();
		G[u].p_b(m_p(v,w));
		G[v].p_b(m_p(u,w));
	}
	int ans=1;
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		dfs(i);
		ans*=f(1,30,0);
		ans%=mod;
		for(int i=1;i<=tot;i++) ch[i][0]=ch[i][1]=0;
		tot=1;
	}
	printf("%lld\n",ans);
    return 0;
}
```
