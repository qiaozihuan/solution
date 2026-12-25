~~没有题解，吃个螃蟹。~~

考虑用线段树维护。

维护两个值，一个 $sum_{l,r}$ 表示该区间骑士总消耗时间，一个 $R_{l,r}$ 表示该区间骑士访谈后最后的时间。注意题目要求对于骑士 $i$，结束时间为 $t_i+d_i$ 不是 $t_i+d_i-1$。

考虑如何 $\text{pushup}$，如果左儿子的 $R$ 值超过右儿子的起始点，那么右儿子所有骑士访谈时间都要往后顺延，判断左儿子的 $R$ 值加上右儿子所有骑士总时间是否超过右儿子的 $R$ 值即可。

考虑如何 $\text{query}$，访问右儿子时，将左儿子的 $R$ 值传入，算答案时取 $\text{max}$ 即可。

### code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;

int q,t[N],num[N];
#define ls rt<<1
#define rs rt<<1|1
#define lson ls,l,mid
#define rson rs,mid+1,r
int sum[N<<2],R[N<<2];
void push_up(int rt){
	sum[rt]=sum[ls]+sum[rs];
	R[rt]=max(R[ls]+sum[rs],R[rs]);
}
void update(int rt,int l,int r,int pos,int k){
	if(l==r) return sum[rt]=k,R[rt]=l+k,void();
	int mid=(l+r)>>1;
	if(pos<=mid) update(lson,pos,k);else update(rson,pos,k);
	push_up(rt);
}
int query(int rt,int l,int r,int ql,int qr,int now){
	if(ql<=l&&r<=qr) return max(R[rt],now+sum[rt]);
	int mid=(l+r)>>1,resl=0,resr=0;
	if(ql<=mid) resl=query(lson,ql,qr,now);
	if(mid<qr) resr=query(rson,ql,qr,resl);
	return max(resl,resr);
}

signed main(){
	scanf("%lld",&q);
	for(int i=1,x;i<=q;i++){
		char op=getchar();
		while(op!='?'&&op!='+'&&op!='-') op=getchar();
		if(op=='+'){
			scanf("%lld%lld",&t[i],&num[i]);
			update(1,1,N,t[i],num[i]);
		}
		if(op=='-'){
			scanf("%lld",&x);
			update(1,1,N,t[x],0);
		}
		if(op=='?') scanf("%lld",&x),printf("%lld\n",max(0ll,query(1,1,N,1,x,0)-x));
	}
	return 0;
}
```
