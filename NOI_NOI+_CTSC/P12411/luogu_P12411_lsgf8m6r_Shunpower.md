CQ_Bob 出的数据结构小练习。/qq

-----------

一眼考虑对 $k$ 根号分治，对于 $k>\sqrt n$ 的部分我们发现是简单的：每次只会删去 $\mathcal O(\sqrt n)$ 个节点不考虑其颜色。所以我们把询问离线到 $dep$，每次用长剖暴力跳 $k$ 级祖先删掉这 $\mathcal O(\sqrt n)$ 个节点的颜色，取答案之后再补回去。此过程维护颜色桶即可。

考虑 $k<\sqrt n$ 怎么办。我们对每种 $k$ 都独立开，然后我们继承 $k>\sqrt n$ 的想法把询问离线到 $dep$，考虑一种颜色完全被删掉而不计入答案的限制非常强：至少全部都要在根到查询点 $x$ 的链上，并且 $dep$ 全都与 $k$ 同余。所以我们考虑维护有多少种颜色满足这些条件以至于被完全删掉。

考虑离线到 $dep$ 之后我们需要每次支持新增一个颜色，维护该颜色的“可完全被删掉”性。

- 首先如果该颜色新加入的点不在上一个点的子树中，说明不构成一条链，也一定不可能完全被删掉。
- 其次如果该颜色新加入的点不与之前的点 $dep$ 模 $k$ 同余，说明在该 $k$ 情况下无论查询的点模 $k$ 是多少，都一定至少有一个点删不掉。
- 其它情况，这种颜色构成一条链，它将导致链底那个点的子树中，所有 $dep$ 模 $k$ 与它同余的点数不到这个颜色。

那么我们考虑直接维护每个点少数多少种颜色，这样加上总的颜色数就是答案了。我们需要维护区间 $dep$ 模 $k$ 点的 $\pm 1$ 修改（链底会变化），并单点查询。

考虑我们产生了 $\mathcal O(n\sqrt n)$ 次修改，但总共只有 $\mathcal O(q)$ 次查询。那么我们用差分转置之后只需找一种 $\mathcal O(1)$ 修改，$\mathcal O(\sqrt n)$ 查询的办法，显然分块即可。

然后就被卡空间了。我们始终要存储每种模 $k$ 剩余系的差分数组。不过可以注意到每次单点修改只影响 $\mathcal O(1)$ 个位置的差分，所以每个 $k$ 只有 $\mathcal O(n)$ 个位置的差分是有用的，因此我们可以考虑使用哈希表存储差分数组。

然后就被卡时间了。STL 跑得太慢了，自己写又不方便。注意到我们每轮 $k$ 之间可以不清空差分数组，所以不如调块长，将根号分治的阈值 $k$ 调到 $100$ 左右并把整个代码里的 `vector` 全部删掉换成静态数组就能把空间卡过去。

然后我们发现长剖 cache miss 太多了还是 TLE 了，考虑换一种 K 级祖先办法。考虑我们暴力跳长剖链也是对的：只有 $\mathcal O(\sqrt n)$ 次切换重链。所以我们直接暴力维护长剖链，并实现跳长剖链即可。这样内存比较连续可以通过：[Link](https://www.luogu.com.cn/record/216244240)（未精细调整阈值）。

或者聪明一点，你发现可以把每种剩余系独立开来做。我们总是只查询一个 $dep$ 模 $k$ 意义下的点值，修改也恰好只修改一个 $dep$ 模 $k$ 意义下的区间值。所以我们可以在查询之前只做这个剩余系的修改，进一步地我们可以再离线一次，直接把每个剩余系独立出来做，这样就不用考虑剩余系的问题了。这个做法的空间和时间都可以接受，只不过常数其实会比刚刚那个做法大一些，写出来还是需要卡常。我们调节一下阈值就可以通过：[Link](https://www.luogu.com.cn/record/216244179)（阈值为 $500$）。

-------

下面是经历过一些卡常但是至少还有可读性的，第二种办法的代码。如果需要第一种办法的代码可以找我。

```cpp
int n,m;
int c[N];
int u,v;
int e;
int head[N],to[N<<1],nxt[N<<1];
void addedge(int u,int v){
	e++;
	nxt[e]=head[u];
	to[e]=v;
	head[u]=e;
}
int blo;
struct queries{
	int x,k;
} q[N];
int dep[N];
int eachdep[N];
int eachqry[N];
int dfn[N],siz[N];
int tot;
int subdep[N],hson[N];
int f[N][18];
void dfs(int x,int fa){
	tot++;
	dfn[x]=tot;
	siz[x]=1;
	f[x][0]=fa;
	subdep[x]=0;
	int maxdep=-1;
	for(int i=head[x];~i;i=nxt[i]){
		int y=to[i];
		if(y==fa) continue;
		dep[y]=dep[x]+1;
		dfs(y,x);
		siz[x]+=siz[y];
		if(maxdep<subdep[y]){
			maxdep=subdep[y];
			hson[x]=y;
		}
	}
	subdep[x]=maxdep+1;
}
int ofl[N];
int lst[N];
int ans[N];
int bel[N];
bool subtree(int x,int y){
	return dfn[x]<=dfn[y]&&dfn[y]<dfn[x]+siz[x];
}
int sum[N];
int loose[N];
vector <pii> oper[N];
void add(int rt,int v){//dfn[rt]~dfn[rt]+siz[rt]-1, dep mod k = rem, +v
	loose[dfn[rt]]+=v;
	sum[bel[dfn[rt]]]+=v;
	if(dfn[rt]+siz[rt]<=n){
		loose[dfn[rt]+siz[rt]]-=v;
		sum[bel[dfn[rt]+siz[rt]]]-=v;
	}
}
int query(int rt){//dfn[rt], dep mod k = rem, sum
	int ans=0;
	fr1(i,1,bel[dfn[rt]]-1) ans+=sum[i];
	for(int i=dfn[rt];bel[i]==bel[dfn[rt]];i--) ans+=loose[i];
	return ans;
}
int cntb;
int bol[N];
void addto(int x){
	if(!bol[x]) cntb++;
	bol[x]++;
}
void delto(int x){
	if(bol[x]==1) cntb--;
	bol[x]--;
}
namespace Kancestor{
	int top[N],len[N];
	int D[N],U[N],id[N];
	int cnt1,cnt2;
	void dfs2(int x,int tp,int fa){
		top[x]=tp;
		len[tp]++;
		if(hson[x]) dfs2(hson[x],tp,x);
		for(int i=head[x];~i;i=nxt[i]){
			int y=to[i];
			if(y!=hson[x]&&y!=fa) dfs2(y,y,x);
		}
	}
	void down(int x,int bg,int len){
		if(!x) return;
		cnt1++;
		D[cnt1]=x;
		down(hson[x],bg,len+1);
	}
	void up(int x,int bg,int len,int limit){
		if(limit==-1) return;
		cnt2++;
		U[cnt2]=x;
		up(f[x][0],bg,len+1,limit-1);
	}
	void init(){
		fr1(j,1,17){
			fr1(i,1,n){
				f[i][j]=f[f[i][j-1]][j-1];
			}
		}
		dfs2(1,1,0);
		fr1(i,1,n){
			if(top[i]==i){
				id[i]=cnt1+1;
				down(i,i,0);
				up(i,i,0,len[i]);
			}
		}
	}
	int ancestor(int x,int k){
		if(k==0) return x;
		int lg=31-__builtin_clz(k);
		x=f[x][lg];
		int rem=k-(1<<lg);
		k=dep[x]-dep[top[x]];
		if(rem<=k) return D[id[top[x]]+k-rem];
		else return U[id[top[x]]+rem-k];
	}
};
// #define Shun cute
int main(){
#ifdef Shun
	freopen("moon.in","r",stdin);
	freopen("moon.txt","w",stdout);
#endif
	memset(head,-1,sizeof head);
	ios::sync_with_stdio(false);
	cin>>n>>m;
	fr1(i,1,n) cin>>c[i];
	fr1(i,2,n){
		cin>>u>>v;
		addedge(u,v);
		addedge(v,u);
	}
	fr1(i,1,m) cin>>q[i].x>>q[i].k;
	dfs(1,0);
	fr1(i,1,n) eachdep[i]=i;
	sort(eachdep+1,eachdep+n+1,[](int &x,int &y){
		return dep[x]<dep[y];
	});
	dep[n+1]=1e9;
	q[m+1].x=n+1;
	eachdep[n+1]=n+1;
	blo=500;
	fr1(i,1,n) bel[i]=(i-1)/blo+1;
	fr1(k,1,blo){
		fr1(i,0,k-1) oper[i].clear();
		fr1(i,1,V) lst[i]=0;
		int qc=0;
		fr1(i,1,m){
			if(q[i].k==k){
				qc++;
				ofl[qc]=i;
			}
		}
		ofl[qc+1]=m+1;
		sort(ofl+1,ofl+qc+1,[](int &x,int &y){
			return dep[q[x].x]<dep[q[y].x];
		});
		int cnt=0,l=1,ql=1;
		fr1(i,0,n){
			while(dep[eachdep[l]]==i){
				int j=eachdep[l];
				if(lst[c[j]]==-1) goto label;
				if(!lst[c[j]]){
					cnt++;
					lst[c[j]]=j;
					oper[dep[j]%k].pb(mp(j,1));
				}
				else{
					if(!subtree(lst[c[j]],j)||dep[lst[c[j]]]%k!=dep[j]%k){
						oper[dep[lst[c[j]]]%k].pb(mp(lst[c[j]],-1));
						lst[c[j]]=-1;
					}
					else{
						oper[dep[j]%k].pb(mp(lst[c[j]],-1));
						lst[c[j]]=j;
						oper[dep[j]%k].pb(mp(j,1));
					}
				}
				label:
				l++;
			}
			while(dep[q[ofl[ql]].x]==i){
				int j=ofl[ql];
				oper[dep[q[j].x]%k].pb(mp(j,0));
				ans[j]+=cnt;
				ql++;
			}
		}
		fr1(i,0,k-1){
			for(auto j:oper[i]){
				if(!j.se) ans[j.fi]+=query(q[j.fi].x);
			}
			for(auto j:oper[i]){
				if(j.se) add(j.fi,j.se);
				else ans[j.fi]-=query(q[j.fi].x);
			}
		}
	}
	int qc=0;
	fr1(i,1,m){
		if(q[i].k>blo){
			qc++;
			ofl[qc]=i;
		}
	}
	ofl[qc+1]=m+1;
	sort(ofl+1,ofl+qc+1,[](int &x,int &y){
		return dep[q[x].x]<dep[q[y].x];
	});
	int ql=1;
	Kancestor::init();
	int l=1;
	fr1(i,0,n){
		while(dep[eachdep[l]]==i){
			int j=eachdep[l];
			addto(c[j]);
			l++;
		}
		while(dep[q[ofl[ql]].x]==i){
			int j=ofl[ql];
			int x=q[j].x;
			vector <int> rollback;
			while(1){
				delto(c[x]);
				rollback.pb(x);
				if(dep[x]<q[j].k) break;
				x=Kancestor::ancestor(x,q[j].k);
			}
			ans[j]=cntb;
			for(auto j:rollback) addto(c[j]);
			ql++;
		}
	}
	fr1(i,1,m) cout<<ans[i]<<'\n';
	// cerr<<clock()<<endl;
	ET;
}
//ALL FOR Zhang Junhao.
```

总时间复杂度 $\mathcal O(n\log n+(n+q)\sqrt n)$，前面的 $\mathcal O(n\log n)$ 来自长剖的预处理。
