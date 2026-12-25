# P547 题解

## 前置知识

树链剖分，归并排序。

## 题目分析

$\sout{非常好的题目，使我的脑子旋转，调了半年终于调出来了}$。

题意比较简单，不赘叙了。

观察题目范围，发现 $k \le 20$，这个数据比较小，提示可以直接暴力求解，对于每一个线段树节点开一个数组，表示前 20 大的骑士，每次合并时可以用归并排序，并且保证数组是有序的。

删数时可以给数组丢到 multiset 里，然后取前 20 大的就可以了。

查询时同样用归并排序即可。

如果你一直获得 33 的高分，需注意，每次删一个骑士只用删一个！

## Code

```
#include<iostream>
#include<algorithm>
#include<cstring>
#include<queue>
#include<set>
using namespace std;
const int N=1e5+10;
int h[N],e[N*2],ne[N*2],w[N*2],idx;
int dep[N],son[N],sz[N],fa[N],top[N],id[N],cnt;
multiset<int,greater<int> >ms;
int ans[25],ap=0;
int Ans[25],Ap=0;
void add(int a,int b){
	e[idx]=b,ne[idx]=h[a],h[a]=idx++;
}
struct knight{
	int f,p;
}k[N];
int n,m,q,s;
void dfs_son(int u,int f,int d){
    dep[u]=d,sz[u]=1,fa[u]=f;
    for(int i=h[u];~i;i=ne[i]){
        int j=e[i];
        if(j==f)continue;
        dfs_son(j,u,d+1);
        sz[u]+=sz[j];
        if(sz[son[u]]<sz[j])son[u]=j;
    }
}
void dfs(int u,int t){
    top[u]=t,id[u]=++cnt;
    if(!son[u])return;
    dfs(son[u],t);
    for(int i=h[u];~i;i=ne[i]){
        int j=e[i];
        if(j==son[u]||j==fa[u])continue;
        dfs(j,j);
    }
}
struct node{
    int l,r,kn[25],p;
}tr[N*4];
void pushup(int u){
    auto &rt=tr[u],&ls=tr[u<<1],&rs=tr[u<<1|1];
    int i=1,j=1;
    rt.p=0;
    while(i<=ls.p&&j<=rs.p&&rt.p<=20){
        if(ls.kn[i]>rs.kn[j])rt.kn[++rt.p]=ls.kn[i],i++;
        else rt.kn[++rt.p]=rs.kn[j],j++;
    }
    while(i<=ls.p&&rt.p<=20)rt.kn[++rt.p]=ls.kn[i],i++;
    while(j<=rs.p&&rt.p<=20)rt.kn[++rt.p]=rs.kn[j],j++;
}
void build(int u,int l,int r){
    tr[u]={l,r};
    if(l==r)return;
    int mid=(l+r)>>1;
    build(u<<1,l,mid),build(u<<1|1,mid+1,r);
}
void modify(int u,int pos,int k,int f){
    if(tr[u].l==tr[u].r){
        if(f){
            ms.clear();
            for(int i=1;i<=tr[u].p;i++)ms.insert(tr[u].kn[i]);
            ms.insert(k);
            tr[u].p=0;
            for(auto i:ms){
                tr[u].kn[++tr[u].p]=i;
                if(tr[u].p==20)break;
            }
        }
        else{
            ms.clear();
            for(int i=1;i<=tr[u].p;i++)ms.insert(tr[u].kn[i]);
            tr[u].p=0;
            for(auto i:ms){
                if(i==k)continue;
                tr[u].kn[++tr[u].p]=i;
            }
        }
        return;
    }
    int mid=(tr[u].l+tr[u].r)>>1;
    if(pos<=mid)modify(u<<1,pos,k,f);
    else modify(u<<1|1,pos,k,f);
    pushup(u);
}
void query(int u,int l,int r){
    if(tr[u].l>=l&&tr[u].r<=r){
        int i=1,j=1;
        Ap=0;
        while(i<=ap&&j<=tr[u].p&&Ap<=20){
            if(ans[i]>tr[u].kn[j])Ans[++Ap]=ans[i],i++;
            else Ans[++Ap]=tr[u].kn[j],j++;
        }
        while(i<=ap&&Ap<=20)Ans[++Ap]=ans[i],i++;
        while(j<=tr[u].p&&Ap<=20)Ans[++Ap]=tr[u].kn[j],j++;
        swap(Ans,ans);
        swap(Ap,ap);
        return;
    }
    int mid=(tr[u].l+tr[u].r)>>1;
    if(l<=mid)query(u<<1,l,r);
    if(r>mid)query(u<<1|1,l,r);
}
void query_path(int u,int v){
	ap=0;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])swap(u,v);
        query(1,id[top[u]],id[u]);
        u=fa[top[u]];
    }
    if(dep[u]<dep[v])swap(u,v);
    query(1,id[v],id[u]);
}
int main(){
	memset(h,-1,sizeof h);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int a,b;
		cin>>a>>b;
		add(a,b),add(b,a);
	}
	dfs_son(1,-1,1);
	dfs(1,1);
 	build(1,1,N);
	cin>>m;
	for(int i=1;i<=m;i++){
		int a,p;
		cin>>a>>p;
		k[i]={a,p};
		modify(1,id[p],a,1);
	}
	cin>>q>>s;
	int op,u,v;
	while(q--){
		cin>>op>>u>>v;
		if(op==1){
			query_path(u,v);
			if(!ap)cout<<-1<<'\n';
			else{
			    for(int i=1;i<=min(s,ap);i++)cout<<ans[i]<<' ';
			    cout<<'\n';
			}
		}
		if(op==2){
		    modify(1,id[k[u].p],k[u].f,0);
		    modify(1,id[v],k[u].f,1);
			k[u].p=v;
		}
		if(op==3){
		    modify(1,id[k[u].p],k[u].f,0);
		    modify(1,id[k[u].p],v,1);
			k[u].f=v;
		}
	}
	return 0;
}
```
