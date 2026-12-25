### 题面
给定一个长度为 $N$ 的序列 $a_i$，你可以进行无数次下面这个操作：

- 选定一个大小不小于 $2$ 的区间，使得这个区间里的数等于这个区间里的最大值。

你需要用这些操作使得 $a_i=b_i$，求最多能使得多少数满足要求。

### 思路
我们要将 $a_i$ 变成 $b_i$，应该优先用 $a$ 内前后第一个 $a_{L_i}=a_{R_i}=b_i$ 且中间没有比 $b_i$ 大的值。因为这样在保证变化的情况下对整个对列影响最少，考虑的也不多，所以一定不劣。

于是将序列抽象成每一段染色接起来的玩意，不难想到 dp。

设 $f_{i,0/1}$ 指染了 $[L_i,i]/[i,R_i]$ 区间的色所能得到的最大贡献，转移就出来了：

$$f_{i,0}=\max(f_{j,0}+1)\ (L_j\leq L_i)$$

$$f_{i,0}=\max(f_{j,1}+1)\ (R_j\leq L_i)$$

第一个就是同向的两个合并，因为可以先染 $i$，所以只要不染掉 $L_j$ 就行。

第二个就是不能把 $R_j$ 染掉。

优化就是发现我们关于 $L_j$ 的加的都是 $f_{j,0}$，关于 $R_j$ 的加的都是 $f_{j,1}$，所以建两棵权值线段树维护最大值，就优化到 $O(n\log n)$ 的了。

至于维护 $L_i$ 和 $R_i$ 不管是用单调栈还是 st 表都可以降低时间复杂度，我这里用的是 st 表。

### 代码
```cpp
#include<bits/stdc++.h>
#define Maxn 100005 
using namespace std;
int a[Maxn],b[Maxn];
int f[Maxn][2],l[Maxn],r[Maxn];
struct Tree {
    int val[Maxn<<2];
    #define lson x<<1,l,mid 
    #define rson x<<1|1,mid+1,r 
    void merge(int x,int l,int r,int u,int w) {
        if(l == r)return val[x]=max(val[x],w),void();
        int mid=l+r>>1;
        if(u<=mid) merge(lson,u,w);
        else merge(rson,u,w);
        val[x]=max(val[x<<1],val[x<<1|1]);
    }
    int query(int x,int l,int r,int L,int R) {
        if(L<=l&&r<=R)return val[x];
        int mid=l+r>>1,ans=0;
        if(L<=mid)ans=max(ans,query(lson,L,R));
        if(mid<R)ans=max(ans,query(rson,L,R));
        return ans;
    }
} tr[2];
int opt[Maxn][18],nxt[Maxn<<1],c[Maxn<<1],n;
void rmq() {
	for(int i=1;i<=n;i++)opt[i][0]=a[i];
	for(int j=1;j<=17;j++)
		for(int i=1;i<=n-(1<<j)+1;i++)
			opt[i][j]=max(opt[i][j-1],opt[i+(1<<(j-1))][j-1]);
}
int qmax(int l,int r) {int t=log2(r-l+1);return max(opt[l][t],opt[r-(1<<t)+1][t]);}
int find(int x,int l,int r) {
    int mid,ans = 0;
    while(l <= r) {
        mid=l+r>>1;
        if(c[mid] >= x)
            ans=mid,r=mid-1;
        else l=mid+1;
    } return ans;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int tot = 0;
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i],c[++tot]=a[i];
	for(int i=1;i<=n;i++)cin>>b[i],c[++tot]=b[i];
	sort(c+1,c+tot+1);
	int m=unique(c+1,c+tot+1)-c-1;
	for(int i=1;i<=n;i++)a[i]=find(a[i],1,m),b[i]=find(b[i],1,m);
	for(int i=1;i<=n;i++)nxt[a[i]]=i,l[i]=nxt[b[i]];
	for(int i=1;i<=m;i++)nxt[i]=r[i]=n+1; 
	for(int i=n;i>=1;i--){
		nxt[a[i]]=i;
		r[i]=nxt[b[i]];
	} rmq();
    for(int i=1;i<=n;i++) {
		if(qmax(l[i],i)>b[i])l[i]=0;
		if(qmax(i,r[i])>b[i])r[i]=n+1;
        if(l[i] != 0)f[i][0]=max({f[i][0],tr[0].query(1,1,n,1,l[i])+1,tr[1].query(1,1,n,1,l[i])+1});
        if(r[i] != n+1)f[i][1]=max({f[i][1],tr[0].query(1,1,n,1,n)+1,tr[1].query(1,1,n,1,r[i])+1});
        if(l[i] != 0)tr[0].merge(1,1,n,l[i],f[i][0]);
        if(r[i] != n+1)tr[1].merge(1,1,n,r[i],f[i][1]);
    } int maxn = 0;
    for(int i=1;i<=n;i++)
        maxn=max({maxn,f[i][0],f[i][1]});
    cout << maxn;
    return 0;
}
```
