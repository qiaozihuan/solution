题目看着一大长串，实际上就是带修求子树中第 $k$ 小的异或和。

求一个集合的第 $k$ 小异或和可以用线性基解决，这里我们要求子树的线性基，并且需要支持单点修改，想到线段树维护。

于是我们用线段树维护 dfs 序上区间的线性基，每次查询时将区间线性基取出即可，注意要化成规范型。

代码如下：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<cstring>
#define int long long
using namespace std;
int n,id,q,a[50005],f[50005],dep[50005],son[50005],siz[50005],dfn[50005],nfd[50005],tot;
struct node{
    int p[61];
}tr[200005];
vector<int>s[50005];
void insert(node &x,int v){
    for(int i=60;i>=0;i--){
        if((v&(1ll<<i))==0) continue;
        if(!x.p[i]){
            x.p[i]=v;
            return;
        }else v^=x.p[i];
    }
}
node pushup(node x,node y){
    for(int i=60;i>=0;i--) if(y.p[i]) insert(x,y.p[i]);
    return x;
}
void build(int k,int l,int r){
	if(l==r){
		insert(tr[k],a[nfd[l]]);
		return;
	}
	int mid=(l+r)/2;
	build(k*2,l,mid);build(k*2+1,mid+1,r);
	tr[k]=pushup(tr[k*2],tr[k*2+1]);
}
void update(int k,int l,int r,int x,int v){
	if(r<x||l>x) return;
	if(l==r){
		for(int i=0;i<=60;i++) tr[k].p[i]=0;
		insert(tr[k],v);
		return;
	}
	int mid=(l+r)/2;
	update(k*2,l,mid,x,v),update(k*2+1,mid+1,r,x,v);
	tr[k]=pushup(tr[k*2],tr[k*2+1]);
}
node query(int k,int l,int r,int x,int y){
    node res;memset(res.p,0,sizeof(res.p));
    if(r<x||l>y) return res;
    if(x<=l&&r<=y) return tr[k];
    int mid=(l+r)/2;
    return pushup(query(k*2,l,mid,x,y),query(k*2+1,mid+1,r,x,y));
}
void dfs(int x,int fa){
    dep[x]=dep[fa]+1;siz[x]=1;f[x]=fa;dfn[x]=++tot;nfd[tot]=x;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(y==fa) continue;
        dfs(y,x);siz[x]+=siz[y];
        if(siz[son[x]]<siz[y]) son[x]=y;
    }
}
signed main(){
	cin>>n>>id;
	for(int i=1;i<n;i++){
		int x,y;cin>>x>>y;
		s[x].push_back(y);
		s[y].push_back(x);
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	cin>>q;
	dfs(1,0);build(1,1,n);
	while(q--){
		int op,x,y;cin>>op>>x>>y;
		if(op==1){
			update(1,1,n,dfn[x],y);
		}else{
			node res=query(1,1,n,dfn[x],dfn[x]+siz[x]-1);
			for(int i=60;i>=0;i--){
				for(int j=i-1;j>=0;j--){
					if(res.p[i]&(1ll<<j)) res.p[i]^=res.p[j];
				}
			}
			if(y==1) cout<<0<<endl;
			else{
				y--;
				int v[65],tot=0,ans=0;
				for(int i=0;i<=60;i++) if(res.p[i]) v[++tot]=res.p[i];
				if(y>=(1ll<<tot)) cout<<-1<<endl;
				else{
					for(int i=1;i<=tot;i++){
						if(y&(1ll<<(i-1))) ans^=v[i];
					}
					cout<<ans<<endl;
				}
			}
		}
	}
	return 0;
}
```
