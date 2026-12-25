KDT 简单题。

输入的每块巧克力就是一个点，查询就是看一棵子树内 $(l,r),(u,d)$ 两两配对 check，如果全合法（$<c$），那么返回 $sum$，都不满足，返回 $0$，否则递归左右子树（如果有的话）。

数据范围很小，交替分割法不比方差分割法慢多少的。

记得开 long long。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=50001;
int n,m,a,b,c,rt,g[N];
struct KDT{
    int l,r,u,d,b,ls,rs,x,y,v;
	#define ls t[u].ls
	#define rs t[u].rs
}t[N];
void up(int u){
    t[u].b=t[ls].b+t[rs].b+t[u].v;
    t[u].l=t[u].r=t[u].x;
    t[u].u=t[u].d=t[u].y;
    if(ls){
        t[u].l=min(t[u].l,t[ls].l);
        t[u].d=min(t[u].d,t[ls].d);
        t[u].r=max(t[u].r,t[ls].r);
        t[u].u=max(t[u].u,t[ls].u);
    }
    if(rs){
        t[u].l=min(t[u].l,t[rs].l);
        t[u].d=min(t[u].d,t[rs].d);
        t[u].r=max(t[u].r,t[rs].r);
        t[u].u=max(t[u].u,t[rs].u);
    }
}
bool cmpx(int x,int y){
	return t[x].x<t[y].x;
}
bool cmpy(int x,int y){
	return t[x].y<t[y].y;
}
int build(int u,int l,int r,bool p){
    if(l>r) return 0;
    int mid=l+r>>1;
    if(p) nth_element(g+l,g+mid,g+r+1,cmpx);
    else nth_element(g+l,g+mid,g+r+1,cmpy);
    u=g[mid];
    ls=build(ls,l,mid-1,!p);
    rs=build(rs,mid+1,r,!p);
    up(u);
    return u;
}
bool check(int x,int y){
    return x*a+y*b<c;
}
int qsum(int u){
	int sum=0;
	sum+=check(t[u].l,t[u].u);
	sum+=check(t[u].l,t[u].d);
	sum+=check(t[u].r,t[u].u);
	sum+=check(t[u].r,t[u].d);
	if(sum==4) return t[u].b;
	if(!sum) return 0;
	int ans=0;
	if(check(t[u].x,t[u].y)) ans+=t[u].v;
	if(ls) ans+=qsum(ls);
	if(rs) ans+=qsum(rs);
	return ans;
}
signed main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>t[i].x>>t[i].y>>t[i].v,g[i]=i;
    rt=build(rt,1,n,1);
    while(m--){
        cin>>a>>b>>c;
        cout<<qsum(rt)<<endl;
    }
}
```
