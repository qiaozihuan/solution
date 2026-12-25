## 前言
线段树豪题。
## 大致思路
一看到区间查询，本能想到线段树。但是，线段树并不能很好地处理互质一类的问题。

看见初始的所有电台都是关闭的，且修改是单点状态取反，于是我们想到了用 set 来维护。因为电台最大 $10^6$，所以我们可以给每个小于等于 $10^6$ 的质数都开一个 set，将一个数进行质因数分解，把每个是它质因数的 set 里加入该数。

但我们并没有解决查询的问题。于是我们尝试让线段树里的每个点去记录它前面最大的开启了的且与它不互质的电台。每次查询就去看区间 $l$ 到 $r$ 的最大数，如果大于等于 $l$，就说明有解。

于是我们每次将一个数质因数分解后，查找它的质因数的 set 里面第一个比它大的电台，尝试去更新它的前驱，并且找到最大的比它小的电台，更新自己的前驱。

删除操作就是将每个前驱是该电台的电台重新查一次前驱，再将质因数的 set 里的该数删除即可。

但是这样做有可能会 TLE。其实是我们每次插入删除数，都会查一次该数的质因数。但是电台最大也就 $10^6$，我们可以发现一个数它最多被 9 个 set 记录（原因是 $10^6$ 的数最多只能有 9 个互不相同的质数），于是我们把这些数的质因数都预处理出来，就可以 AC 此题。
## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=1e6+5;
int mark[N],prim[N],cnt,vis[N],n,q;
int tr[N<<2];
vector<int>s[N];
set<int>::iterator c;
set<int>st[N],et;
inline void zss(int n){
	for(rint i=2;i<=n;i++){
		if(!mark[i])prim[++cnt]=i;
		for(rint j=1;j<=cnt&&prim[j]*i<=n;j++){
			mark[i*prim[j]]=1;
			if(i%prim[j]==0)break;
		}
	}
}inline void update(int p,int l,int r,int x,int e){
	if(l==r){tr[p]=e;return;}
	int mid=l+r>>1;
	if(x<=mid)update(p<<1,l,mid,x,e);
	else update(p<<1|1,mid+1,r,x,e);
	tr[p]=max(tr[p<<1],tr[p<<1|1]);
}inline int query(int p,int l,int r,int ul,int ur){
	if(ul<=l&&r<=ur)return tr[p];
	int mid=l+r>>1,rs=0;
	if(ul<=mid)rs=query(p<<1,l,mid,ul,ur);
	if(mid<ur)rs=max(rs,query(p<<1|1,mid+1,r,ul,ur));
	return rs;
}
signed main(){
	n=read(),q=read();zss(n);
	for(rint i=1;i<=n;i++){
		int res=i;
		for(rint j=1;j<=cnt&&prim[j]*prim[j]<=res;j++){
			if(res%prim[j]==0){
				s[i].push_back(prim[j]);
				while(res%prim[j]==0)res/=prim[j];
			}
		}if(res>1)s[i].push_back(res);
	}while(q--){
		char e=getchar();
		while(e<'A'||e>'Z')e=getchar();
		if(e=='S'){
			int x=read();
			int pre=0,nxt=INT_MAX;
			for(rint i=0;i<s[x].size();i++){
				int u=s[x][i];
				if(!vis[x])st[u].insert(x);
				else st[u].erase(x);
				c=st[u].lower_bound(x);
				if(c!=st[u].begin())
					--c,pre=max(pre,*c);
				c=st[u].upper_bound(x);
				if(c!=st[u].end()){
					nxt=*c;
					if(!vis[x]){
						int rs=query(1,1,n,nxt,nxt);
						if(rs<x)update(1,1,n,nxt,x);
					}else{
						int pr=0;
						for(rint j=0;j<s[nxt].size();j++){
							int v=s[nxt][j];
							c=st[v].lower_bound(nxt);
							if(c!=st[v].begin())
								--c,pr=max(pr,*c);
						}update(1,1,n,nxt,pr);
					}
				}
			}if(!vis[x]){
				vis[x]=1;
				if(pre)update(1,1,n,x,pre);
			}else{
				vis[x]=0;
				update(1,1,n,x,0);
			}	
		}else{
			int l=read(),r=read();
			if(query(1,1,n,1,r)>=l)puts("DA");
			else puts("NE");
		}
	}
	return 0;
}
```
