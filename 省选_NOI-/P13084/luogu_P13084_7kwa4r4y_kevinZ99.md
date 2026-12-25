1.5h 场切了，建议降黄。

注意到两点间可以互相到达的条件就是所有路径上最大点权最小，显然的重构树。

考虑每一个询问的 $(x,y,t)$ 都可以对应到树上的一个子树数颜色数量。

具体的，建立重构树后从 $(x,y)$ 对应的点向上跳找到最大的小于等于 $t$ 的点。

直接转 $dfn$ 单点修改区间颜色数量，直接带修莫队即可。

:::success[AC code]
```cpp
//Author:kevinZ99
namespace my{
	const int N=2e5+5,inf=1000000000;template<typename T>pref T Min(T x,T y){return x<y?x:y;}template<typename T>pref T Max(T x,T y){return x>y?x:y;}template<typename T>pref T Abs(T x){return x<0?-x:x;}
	int n,m,Q,T,tot,cnt,Time,val[N],w[N],siz[N],col[N],a[N],dfn[N],father[N];
	vi g[N];pii c[N];
	struct edge{
		int w,x,y;
	};
	int find(int x){
		return father[x]==x?x:father[x]=find(father[x]);
	}
	int f[N][20],dep[N];
	void dfsi(int x,int fa){
		f[x][0]=fa,dep[x]=dep[fa]+1,siz[x]=1;
		up(i,1,19)f[x][i]=f[f[x][i-1]][i-1];
		dfn[x]=++Time;
		for(int v:g[x])dfsi(v,x),siz[x]+=siz[v];
	}
	struct querys{
		int l,r,t,id;
	};
	vector<querys>q;
	int ans,ret[N],box[N];
	pref void del(int x){
		if(!x)return ;
		ans-=!(--box[x]);
	}
	pref void add(int x){
		if(!x)return ;
		ans+=!box[x]++;
	}
	pref void modify(int l,int r,int t){
		if(l<=c[t].fst&&c[t].fst<=r)
			del(a[c[t].fst]),add(c[t].sed);
		swap(a[c[t].fst],c[t].sed);
	}
	pref void SOLVE(){
		cin>>n>>m>>Q;
		vector<vi>id(n+1,vi(m+1,0));
		up(i,1,n)up(j,1,m)id[i][j]=++tot;
		up(i,1,n)up(j,1,m)cin>>w[id[i][j]];
		up(i,1,n)up(j,1,m)cin>>col[id[i][j]];
		vector<edge>e;
		up(i,1,n)up(j,1,m-1)
			e.push_back({Max(w[id[i][j+1]],w[id[i][j]]),id[i][j+1],id[i][j]});
		up(i,1,n-1)up(j,1,m)
			e.push_back({Max(w[id[i][j]],w[id[i+1][j]]),id[i][j],id[i+1][j]});
		sort(e.begin(),e.end(),[&](edge x,edge y){
			return x.w<y.w;
		});
		up(i,1,N-1)father[i]=i;
		cnt=tot;
		for(auto E:e){
			int tx=find(E.x),ty=find(E.y);
			if(tx==ty)continue;
			val[++cnt]=E.w;
			if(find(cnt)!=ty)father[ty]=find(cnt);
			if(find(cnt)!=tx)father[tx]=find(cnt);
			g[cnt].push_back(tx);
			g[cnt].push_back(ty);
		}
		dn(i,cnt,1)if(!dep[i])dfsi(i,0);
		int L=1,R=0;
		up(step,1,Q){
			int op,x,y,t;
			cin>>op>>y>>x>>t;
			if(op==1)c[++T]={dfn[id[x][y]],t};
			else {
				int p=id[x][y];
				if(w[p]>t){
					q.push_back({dfn[p],dfn[p]+siz[p]-1,-1,static_cast<int>(q.size())});
					continue;
				}
				dn(i,19,0)if(val[f[p][i]]<=t&&f[p][i])p=f[p][i];
//				cout<<x<<' '<<y<<' '<<t<<' '<<p<<' '<<dfn[p]<<' '<<dfn[p]+siz[p]-1<<'\n';
				q.push_back({dfn[p],dfn[p]+siz[p]-1,T,static_cast<int>(q.size())});
			}
		}
		const int B=cnt/static_cast<int>(pow(Q,1.0/3.0));
		sort(q.begin(),q.end(),[&](querys x,querys y){
			return (x.l/B!=y.l/B)?(x.l<y.l):
					((x.r/B!=y.r/B)?(x.r<y.r):
					(((x.r)/B)&1?(x.t<y.t):
					(x.t>y.t)));
		});
		int qlen=static_cast<int>(q.size())-1;
		T=0;
		up(i,1,n*m)a[dfn[i]]=col[i];
		up(i,0,qlen){
			int l=q[i].l,r=q[i].r,t=q[i].t;
			while(L>l)add(a[--L]);
			while(R<r)add(a[++R]);
			while(L<l)del(a[L++]);
			while(R>r)del(a[R--]);
			while(T<t)modify(l,r,++T);
			while(T>t)modify(l,r,T--);
//			cout<<l<<' '<<r<<' '<<t<<' '<<ans<<'\n';
//			up(j,1,2)cout<<box[j]<<" \n"[j==2];
			ret[q[i].id]=ans;
			if(t==-1)ret[q[i].id]=0;
		}up(i,0,qlen)cout<<ret[i]<<'\n';
	}
}
int main(){
	// freopen("pokemon.in","r",stdin);
	// freopen("pokemon.out","w",stdout);
	my::SOLVE();return 0;
}
```
:::
