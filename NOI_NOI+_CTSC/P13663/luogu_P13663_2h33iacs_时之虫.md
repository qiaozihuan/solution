作为我们可爱的猫猫出题人 @[Hoks](https://www.luogu.com.cn/user/551100) 的学弟特地赶来做这个题，无法想出时同学 @[_Z_F_R_](https://www.luogu.com.cn/user/911417) 看完题后很快给出了非常自然的做法，不同于官解，特此记录。

首先容易观察到 $f_i$ 就是子树深度 $\max$。

考虑拆贡献到整个树的每一层。对于同一层（相同深度）的所有节点，我们考虑编号从小到大插入进去，那么我们要维护的东西形如：

+ 从 $u$ 开始往上找到第一个被标记的点 $v$。

+ 将 $u$ 到 $v$ 都打上标记，除了 $u$ 和 $v$ 以外的路径 $a_i$ 和即为插入 $u$ 对答案的影响。

求出路径和是容易的，重点是如何求出 $v$。插入 $u$ 时，设已经插入的点中 dfn 最大的比它小的点编号为 $x$，最小的比它大的点编号为 $y$，那么我们注意到我们要找的 $v$ 就是 $LCA(u,x)$ 和 $LCA(u,y)$ 的深度较大者。

由于 dfs 的过程中给每个点加入对应深度的顺序就是 dfn 排好序的，所以对于每个 $u$ 求出其对应 $x$ 和 $y$ 容易对编号跑单调栈，最后问题就变成了离线快速求 $O(n)$ 对 LCA。

直接 tarjan 离线 LCA 即可，复杂度 $O(n\alpha(n))$。虽然比官解可能劣一点但是能冲过去，而且更好理解。

### code

```cpp
#include <bits/stdc++.h>
//#include <windows.h>
//taskkill /f /im 未命名1.exe
#define ED cerr<<endl;
#define TS cerr<<"I AK IOI"<<endl;
#define cr(x) cerr<<x<<endl;
#define cr2(x,y) cerr<<x<<" "<<y<<endl;
#define cr3(x,y,z) cerr<<x<<" "<<y<<" "<<z<<endl;
#define cr4(x,y,z,w) cerr<<x<<" "<<y<<" "<<z<<" "<<w<<endl;
#define pr(a,l,r) for(int i=l;i<=r;++i) cerr<<a[i]<<' ';ED
#define popcnt __builtin_popcount
#define all(s) s.begin(),s.end()
#define bstring basic_string
//#define add(x,y) (x+=y)%=mod
#define pii pair<int,int>
#define epb emplace_back
#define pb push_back
#define mk make_pair
#define ins insert
#define fi first
#define se second
#define ll long long
//#define ull unsigned long long
using namespace std;
const int N=5e6+5,INF=2e9,mod=1e9+7;
int t,n,m;

inline int read() {
	int f=1,x=0;char s=getchar();
	while(s<'0'||s>'9') {
		if(s=='-') f=-1;
		s=getchar();
	}
	while(s>='0'&&s<='9') {
		x=(x<<3)+(x<<1)+(s^48);
		s=getchar();
	}
	return x*f;
}

struct vct {
	int ne,to,id;
}e[N*6];
int head[N],head2[N],vis[N],dep[N],dfn[N],idx=0,tot=0;
int fa[N],a[N],sm[N],ans[N];vector<int> s[N];
int stk[N],top=0;
//为了卡常，图和 LCA 询问都用链表存。

inline void add(int head[],int u,int v,int id=0) {
	e[++tot]={head[u],v,id},head[u]=tot;
}

int find(int u) {
	if(fa[u]==u) return u;
	else return fa[u]=find(fa[u]);
}

inline void merge(int u,int v) {
	u=find(u),v=find(v);
	if(u!=v) fa[u]=v;
}

void dfs(int u,int Fa) {
	dep[u]=dep[Fa]+1,sm[u]=(sm[Fa]+a[u])%mod;
	s[dep[u]].epb(u),dfn[u]=++idx;
	for(int i=head[u];i;i=e[i].ne) {
		int to=e[i].to;
		if(to==Fa) continue;
		dfs(to,u);
	}
}

void dfs2(int u,int Fa) {
	vis[u]=1;
	for(int i=head[u];i;i=e[i].ne) {
		int to=e[i].to;
		if(to==Fa) continue;
		dfs2(to,u),fa[to]=u;
	}
	for(int i=head2[u];i;i=e[i].ne) {
		int to=e[i].to,id=e[i].id;
		if(vis[to]) {
			int fnd=find(to);
			if(dep[fnd]>dep[ans[id]]) ans[id]=fnd;
		}
	}
}

int main()
{
	n=read()+1,a[1]=read();
	int u;fa[1]=1;
	for(int i=2;i<=n;++i) {
		u=read(),a[i]=read();fa[i]=i;
		add(head,u,i),add(head,i,u);
	}
	dfs(1,0);
	for(int i=1;i<=n;++i) {
		int sz=s[i].size();
		if(!sz) break;top=0;
		for(int j=0;j<sz;++j) {
			int u=s[i][j];
			while(top&&u<s[i][stk[top]]) --top;
			if(top) {
				int v=s[i][stk[top]];
				add(head2,u,v,u),add(head2,v,u,u);
			}
			stk[++top]=j;
		}
		top=0;
		for(int j=sz-1;j>=0;--j) {
			int u=s[i][j];
			while(top&&u<s[i][stk[top]]) --top;
			if(top) {
				int v=s[i][stk[top]];
				add(head2,u,v,u),add(head2,v,u,u);
			}
			stk[++top]=j;
		}
	}
	dfs2(1,-1);ll sum=0;
	for(int i=2;i<=n;++i) {
		if(!ans[i]) sum=(sum+sm[i]-a[i]+mod)%mod;
		else sum=(sum+sm[i]-a[i]-sm[ans[i]]+mod+mod)%mod;
		printf("%lld\n",sum);
	}
	return 0;
}
```
