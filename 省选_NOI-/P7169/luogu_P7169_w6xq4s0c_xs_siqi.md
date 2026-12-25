赛时调了两个小时，终于和暴力全拍上了。但是暴力假了。

线段树 + st 表。

首先我们不难列出一个比较暴力的 dp。设 $f_{i,0}$ 表示目前找到向左第一个 $b_j$ 等于当前的 $a_i$，并将这段区间覆盖为 $a_i$ 时所得的最大价值。$f_{i,1}$ 向右同理。

不妨记 $L_i$ 为从 $i$ 走第一个宇自己相同的位置，$R_i$ 向右同理。

然后大力转移。对于 $f_{i,0}$，我们可以从 $f_{j,0}$ 转移而来，即 $f_{i,0}=f{j,0}+1$。前提是 $L_j\leq L_i$。这是为什么呢？为什么两个区间不能覆盖呢？考虑以下一个情况：


```
a:1 1 3 5 6  ---> 3 3 3 5 6 ---> 3 5 5 5 6
b:3 5 5 5 6       3 5 5 5 6      3 5 5 5 6   
```

在以上这个 $a_i$ 中，我们可以先让 $[1,3]$ 一个区间互相抄袭，然后再让 $[2,4]$ 一个区间互相抄袭。

首先对于这个 $j$ 我知道了 $b_{L_j}=a_j$ 对吧。然后我已经把 $a_{L_j}$ 抄成 $a_j$ 这个值了，如果区间覆盖了，那么这个 $a_{L_j}$ 又变成其他值了，我直接亏麻了。

那为什么能交呢？因为对于 $[L_j,j]$ 这个区间，只有 $b_{L_j}=a_j$（因为 $L_j$ 是第一个对吧）。所以在这个区间内，那我一个都不会亏，无论如何都是赚的，无非是赚的多少的问题嘛。

类似地，$f_{i,0}$ 可以从 $f_{j,1}+1$ 转移而来，前提是 $R_j\leq L_i$。你发现，这个区间又突然没有交了才行！这是为什么？

你想啊，我知道了 $a_{R_j}=b_j$ 对吧，你看你直接把 $a_{R_j}$ 覆盖成别的了，亏爆了。傻逼。

然后对于 $f_{i,1}$ 的转移也是同理的。不多赘述了，直接放核心代码。

```cpp

for(int i=1;i<=n;i++){
	for(int j=i;j>=L[i];j--)
		if(a[j]>b[i]){L[i]=0;break;}
        /*
        这个地方要判断一下你这个区间里面有没有某个 a_j 比 b_i 大。
        因为如果中间有个 a_j 更大，那么我们所有人都会抄这个 a_j 了。
        那么 a_{L_i} 就不可能成为 b_j
        下面同理。
        */
	for(int j=i;j<=R[i];j++)
		if(a[j]>b[i]){R[i]=n+1;break;}
	if(R[i]!=n+1){
		for(int j=0;j<i;j++){
			f[i][1]=max(f[i][1],f[j][0]+1);
			if(R[j]<=R[i])f[i][1]=max(f[i][1],f[j][1]+1);
		}
	}
	if(L[i]){
		for(int j=0;j<i;j++){
			if(L[j]<=L[i])f[i][0]=max(f[i][0],f[j][0]+1);
			if(R[j]<=L[i])f[i][0]=max(f[i][0],f[j][1]+1);
		}
	}
}
```

然后怎么求 $L_i$ 和 $R_i$ 呢。直接记个桶记录上一次的位置即可。因为 $a_i,b_i$ 范围比较大，所以要离散化。

然后我们发现，问题主要是出在了判断 $L_i,R_i$ 上。我们考虑优化这两块地方。

首先，对于中间的 dp，$i$ 仅与 $j$ 有关，可以考虑简单的数据结构优化。不难想到可以直接用两棵权值线段树分别维护 $L$ 和 $R$，分别以 $L_i,R_i$ 为下标记录 $f_{i,0}$ 与 $f_{i,1}$ 即可。

剩下的事就是验证 $L_i$ 和 $R_i$ 了。若 $\max_{j=L_i}^i a_i> b_i$ 那么这个 $L_i$ 一定不满足。这个 $\max$ 可以考虑用 st 表维护。

然后就全部维护完了。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ls rt<<1
#define rs rt<<1|1
using namespace std;
const int maxn=1e5+5;
int n,m,tot,ans,L[maxn],R[maxn],a[maxn],b[maxn],stk[maxn],lst[maxn*2],c[maxn*2],f[maxn][2],t,st[maxn][18],trl0[maxn*8],trr1[maxn*8];
void rmq(){
	for(int i=1;i<=n;i++)st[i][0]=a[i];
	for(int j=1;j<=17;j++)
		for(int i=1;i<=n-(1<<j)+1;i++)
			st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
}
int qmax(int l,int r){
	int t=log2(r-l+1);
	return max(st[l][t],st[r-(1<<t)+1][t]);
}
void pushup(int *tr,int rt){tr[rt]=max(tr[ls],tr[rs]);}
void modify(int *tr,int rt,int l,int r,int ql,int qr,int x){
	if(ql<=l&&r<=qr){tr[rt]=x;return ;}
	int mid=l+r>>1;
	if(ql<=mid)modify(tr,ls,l,mid,ql,qr,x);
	if(qr>mid)modify(tr,rs,mid+1,r,ql,qr,x);
	pushup(tr,rt);
}
int query(int *tr,int rt,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr){return tr[rt];}
	int mid=l+r>>1,ans=0;
	if(ql<=mid)ans=query(tr,ls,l,mid,ql,qr);
	if(qr>mid)ans=max(ans,query(tr,rs,mid+1,r,ql,qr));
	return ans;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]),c[++tot]=a[i];
	for(int i=1;i<=n;i++)scanf("%d",&b[i]),c[++tot]=b[i];
	sort(c+1,c+tot+1);
	int m=unique(c+1,c+tot+1)-c-1;
	for(int i=1;i<=n;i++)a[i]=lower_bound(c+1,c+m+1,a[i])-c;
	for(int i=1;i<=n;i++)b[i]=lower_bound(c+1,c+m+1,b[i])-c;
	
	for(int i=1;i<=n;i++){
		lst[a[i]]=i;
		L[i]=lst[b[i]];
	}
	for(int i=1;i<=m;i++)lst[i]=R[i]=n+1; 
	for(int i=n;i>=1;i--){
		lst[a[i]]=i;
		R[i]=lst[b[i]];
	}
	rmq();
	for(int i=1;i<=n;i++){
		if(qmax(L[i],i)>b[i])L[i]=0;
		if(qmax(i,R[i])>b[i])R[i]=n+1;
		if(R[i]!=n+1)
			f[i][1]=max(f[i][1],query(trl0,1,1,n,1,n)+1),
			f[i][1]=max(f[i][1],query(trr1,1,1,n,1,R[i])+1);
		if(L[i])
			f[i][0]=max(f[i][0],query(trl0,1,1,n,1,L[i])+1),
			f[i][0]=max(f[i][0],query(trr1,1,1,n,1,L[i])+1);
		if(L[i])
			modify(trl0,1,1,n,L[i],L[i],f[i][0]);
		if(R[i]!=n+1)
			modify(trr1,1,1,n,R[i],R[i],f[i][1]);
	}
	for(int i=1;i<=n;i++)ans=max(ans,max(f[i][0],f[i][1]));
	printf("%d\n",ans);
	return 0;
}
```
