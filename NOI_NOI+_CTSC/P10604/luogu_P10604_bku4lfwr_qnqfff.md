### 思路

考虑定根时答案就是 $dep$ 第 $k$ 小，换根一下变成区间加，全局第 $k$ 小，直接分块即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int B=315;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,k,a[100010],ans[100010],pos[100010],b[100010],L[320],R[320],tag[320],dfn[100010],id[100010],tim,ed[100010];vector<array<int,2>>e[100010];
void rebuild(int x){for(int i=L[x];i<=R[x];i++) a[id[i]]+=tag[x],b[i]=a[id[i]];tag[x]=0;sort(b+L[x],b+1+R[x]);}
void modify(int l,int r,int v){
	if(l>r) return ;if(pos[l]==pos[r]){for(int i=l;i<=r;i++) a[id[i]]+=v;rebuild(pos[l]);return ;}
	for(int i=l;i<=R[pos[l]];i++) a[id[i]]+=v;rebuild(pos[l]);for(int i=L[pos[r]];i<=r;i++) a[id[i]]+=v;rebuild(pos[r]);for(int i=pos[l]+1;i<pos[r];i++) tag[i]+=v;
}
int calc(int lim){
	int sum=0;for(int i=1;i<=pos[n];i++){
		int l=L[i],r=R[i],res=0,mid;auto check=[&](int x){return b[x]+tag[i]<=lim;};
		while(l<=r) check(mid=l+r>>1)?res=mid-L[i]+1,l=mid+1:r=mid-1;sum+=res;
	}return sum;
}
int query(){
	int l=1,r=150000,res=r,mid;auto check=[&](int x){return calc(x)>=k+1;};
	while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;return res;
}
signed main(){
	n=read();k=read();for(int i=1;i<n;i++){int u=read(),v=read(),w=read();e[u].push_back({v,w});e[v].push_back({u,w});}
	function<void(int,int)>dfs=[&](int u,int fa){id[dfn[u]=++tim]=u;for(auto v:e[u]) if(v[0]^fa) a[v[0]]=a[u]+v[1],dfs(v[0],u);ed[u]=tim;};dfs(1,0);
	for(int i=1;i<=n;i++) pos[i]=(i-1)/B+1;for(int i=1;i<=pos[n];i++) L[i]=(i-1)*B+1,R[i]=min(i*B,n),rebuild(i);
	function<void(int,int)>_dfs=[&](int u,int fa){
		ans[u]=query();for(auto v:e[u]) if(v[0]^fa){
			modify(dfn[v[0]],ed[v[0]],-v[1]);modify(1,dfn[v[0]]-1,v[1]);modify(ed[v[0]]+1,n,v[1]);_dfs(v[0],u);
			modify(dfn[v[0]],ed[v[0]],v[1]);modify(1,dfn[v[0]]-1,-v[1]);modify(ed[v[0]]+1,n,-v[1]);
		}
	};_dfs(1,0);for(int i=1;i<=n;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
