首先有一个 $O(m^2)$ 的做法，记 $dp_i$ 为必须第 $i$ 个成就的最大答案。转移是容易的：$dp_i=\max\limits_{j=1}^idp_j+v_i$。

发现这个式子有两个条件：
+ $a_j\in a_i$（其中 $a_i$ 表示第 $i$ 个成就所需的关卡集合）
+ $w+tot_j\geq tot_i$（其中 $tot_i$ 表示第 $i$ 个成就所需关卡的难度之和）

再加上 $i<j$ 的限制，发现这是一个三维偏序，直接用 cdq 分治做，暴力枚举 $a_i$ 的子集，可以获得 60pts 左右。

考虑进一步优化，需要一个小 trick。我们将两个 18 位的二进制数 $a_i$ 与 $a_j$ 各自分成前后两半，分别是 $a_i$ 前 $9$ 位 $k$ 和 $a_j$ 后 $9$ 位 $t$ ，用 $f_{k,t}$ 表示 $a_i$ 前 $9$ 是 $k$，$a_j$ 后九位是 $t$ 时的答案。

修改时直接存下来 $a_j$ 的后 $9$ 位，并枚举其前 $9$ 位的超集，进行修改。查询时直接用 $a_i$ 的前 $9$ 位，并枚举后 $9$ 位的子集，答案是所有子集之和。（类似树状数组？）

这么做枚举子集的部分时间复杂度就变成了 $O(2^{\frac{n}{2}})$，总时间复杂度为 $O(2^{\frac{n}{2}}m\log m)$

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,w,cnt;
int b[20];
int dp[200010];
int st[512][512];
void add(int x,int v){
	int gw=x>>9,dw=x&511;
	if(n<=9){
//		printf("%d %d %d\n",x,dw,v);
		st[0][dw]=max(st[0][dw],v);
		return;
	}
	for(int i=gw;i<=511;i=(i+1)|gw){
		st[i][dw]=max(st[i][dw],v);
	}
}
int ask(int x){
	int gw=x>>9,dw=x&511,sum=0;
//		printf("%d %d %d\n",x,gw,dw);
	for(int i=dw;;i=(i-1)&(dw)){
		sum=max(sum,st[gw][i]);
//		printf("%d %d %d\n",gw,dw,i);
		if(!i)break;
	}
	return sum;
}
void clear(int x){
	int gw=x>>9,dw=x&511;
	if(n<=9){
		st[0][dw]=0;
		return;
	}
	for(int i=gw;i<=511;i=(i+1)|gw){
//		printf("%d %d %d\n",gw,dw,i);
		st[i][dw]=0;
	}
}
struct data{
	int val,a,tot,id,sum;
}p[200010],tmp[200010];
bool cmp(data ma,data mi){
	if(ma.tot!=mi.tot)return ma.tot>mi.tot;
	return ma.id<mi.id;
}
void cdq(int l,int r){
//	printf("%d %d\n",l,r);
	if(l==r)return;
	int mid=(l+r)>>1,las=l;
	cdq(l,mid);
	sort(p+l,p+mid+1,cmp);
	sort(p+mid+1,p+r+1,cmp);
	for(int i=mid+1;i<=r;i++){
		while(p[las].tot+w>=p[i].tot&&las<=mid){
			add(p[las].a,dp[p[las].id]);
			las++;
//    printf("?%d\n",las);
		}
		dp[p[i].id]=max(dp[p[i].id],ask(p[i].a)+p[i].val);
//		printf("%d %d %d\n",p[i].id,p[i].val,ask(p[i].a));
	}
	for(int i=l;i<las;i++)
		clear(p[i].a);
	for(int i=l;i<=r;i++)
		tmp[p[i].id]=p[i];
	for(int i=l;i<=r;i++)
		p[i]=tmp[i];
	cdq(mid+1,r);
}
int main(){
//	freopen("xuehua.in","r",stdin);
//	freopen("xuehua.out","w",stdout);
	scanf("%d%d%d",&n,&m,&w);
	for(int i=1;i<=n;i++)
		scanf("%d",&b[i]);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&p[i].val,&p[i].sum);
		for(int j=1;j<=p[i].sum;j++){
			int x;
			scanf("%d",&x);
			p[i].tot+=b[x],p[i].a|=(1<<(x-1));
		}
		p[i].id=i,dp[i]=p[i].val;
	}
	cdq(1,m);
	int ans=0;
	for(int i=1;i<=m;i++)
		ans=max(ans,dp[i]);
	printf("%d",ans);
	return 0;
}
```
::::
