简单的 STB 题。

首先可以知道 Nim 博弈先手必胜的条件是所有石子堆大小异或和 $x$ 不为 $0$。

考虑证明：假设 $x$ 最高位为 $k$，则石子堆中一定有一堆第 $k$ 位为 $1$，我们将这堆石子拿走 $A_i-(A_i\text{ xor }x)$ 个（显然减数小于被减数）。拿走后异或和为 $0$，之后无论对手如何改变异或和，我们都能用类似方法抵消对手的操作，当一堆石子都没有时，异或和为 $0$，对手无法操作，所以一定会输。

经过上面的讨论，我们可以对题面进行转化：支持区间取 $\max$，查询区间异或和，查询区间有多少个数第 $k$ 位为 $1$，因为存在区间取 $\max$ 的操作，考虑 Segment Tree Beats。这些东西在我们修改最大值的时候依次计算影响即可，时间复杂度 $O(n\log n\log V)$ 可以通过本题。

::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int N=2e5+10;
const int inf=1.2e9;
int n,m,a[N];
struct sgt{
	int mn[N<<2],mns[N<<2],cn[N<<2],tmx[N<<2];
	int cnt[30][N<<2],sum[N<<2];
	#define ls (p<<1)
	#define rs (p<<1|1) 
	void push_up(int p){
		sum[p]=(sum[ls]^sum[rs]);
		if(mn[ls]==mn[rs]){
			mn[p]=mn[ls],cn[p]=cn[ls]+cn[rs];
			mns[p]=min(mns[ls],mns[rs]);
		}else if(mn[ls]<mn[rs]){
			mn[p]=mn[ls],cn[p]=cn[ls];
			mns[p]=min(mns[ls],mn[rs]);
		}else if(mn[ls]>mn[rs]){
			mn[p]=mn[rs],cn[p]=cn[rs];
			mns[p]=min(mn[ls],mns[rs]);
		}
		for(int i=0;i<30;i++)cnt[i][p]=cnt[i][ls]+cnt[i][rs];
		return;
	}
	void build(int p,int l,int r){
		tmx[p]=-inf;
		if(l==r){
			mn[p]=sum[p]=a[l],mns[p]=inf,cn[p]=1;
			for(int i=0;i<30;i++)if((a[l]>>i)&1)cnt[i][p]++;
		}else{
			int mid=(l+r)>>1;
			build(ls,l,mid),build(rs,mid+1,r);
			push_up(p);
		}
	}
	void pushmax(int p,int k){
		if(mn[p]>=k)return;
		if(cn[p]&1)sum[p]^=(mn[p]^k);
		for(int i=0;i<30;i++)if((mn[p]>>i)&1)cnt[i][p]-=cn[p];
		for(int i=0;i<30;i++)if((k>>i)&1)cnt[i][p]+=cn[p];
		mn[p]=k,tmx[p]=k;
	}
	void push_down(int p){
		if(tmx[p]==-inf)return;
		pushmax(ls,tmx[p]);
		pushmax(rs,tmx[p]);
		tmx[p]=-inf;return;
	}
	void updmax(int p,int l,int r,int L,int R,int v){
		if(mn[p]>=v)return;
		if(L<=l&&r<=R&&mns[p]>v){
			pushmax(p,v);return;
		}else{
			int mid=(l+r)>>1;push_down(p);
			if(L<=mid)updmax(ls,l,mid,L,R,v);
			if(R>mid)updmax(rs,mid+1,r,L,R,v);
			push_up(p);return;
		}
	}
	int queryxor(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return sum[p];
		int mid=(l+r)>>1,res=0;push_down(p);
		if(L<=mid)res^=queryxor(ls,l,mid,L,R);
		if(R>mid)res^=queryxor(rs,mid+1,r,L,R);
		return res;
	}
	int querybit(int p,int l,int r,int L,int R,int k){
		if(L<=l&&r<=R)return cnt[k][p];
		int mid=(l+r)>>1,res=0;push_down(p);
		if(L<=mid)res+=querybit(ls,l,mid,L,R,k);
		if(R>mid)res+=querybit(rs,mid+1,r,L,R,k);
		return res;
	}
}tr;
int main(){
	scanf("%d %d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",a+i);
	tr.build(1,1,n);
	while(m--){
		int o,l,r,v,hb,val; 
		scanf("%d %d %d %d",&o,&l,&r,&v);
		if(o==1)tr.updmax(1,1,n,l,r,v);
		else{
            val=v^tr.queryxor(1,1,n,l,r);
			if(!val)printf("0\n");
			else{
				for(int i=0;i<30;i++)if((val>>i)&1)hb=i;
				printf("%d\n",tr.querybit(1,1,n,l,r,hb)+((v>>hb)&1));
			}
		}
	} 
	return 0;
}
```

::::

如有错误，请指出。
