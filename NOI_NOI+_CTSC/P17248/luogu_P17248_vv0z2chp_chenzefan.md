[题目传送门](https://www.luogu.com.cn/problem/P17248)
## 思路
场切了，非常震撼，竟然能第十名。

> 题意：给定区间 $[l,r]$ 内的数，要分组使得每组异或和的乘积最大。答案对 $998244353$ 取模。

首先要知道，对于 $a,b\ge 2$，$ab\ge a\oplus b$。因为 $ab\ge 2\times \max(a,b)\ge a+b\ge a\oplus b$。最后一步是因为异或为不进位加法。

因此，对于所有 $\ge2$ 的数，单独成组总是优于合并。

而 $0$ 由于不会改变异或值（$x\oplus 0=x$），且单独成组会使乘积变 $0$，所以可以随意加入任何组，但是不能单独为一组。

剩下就是 $1$ 了，显然要么单独成组，要么与某些数异或。显然与偶数异或更优，与奇数异或反而会变小。先判掉区间全 $0$ 的，反之就有非零数，那么这些 $0$ 就可以扔了。基础的答案就是 $P=\displaystyle\prod_{x\in[l,r],x\ge2}x$。然后再看 $1$ 带来的贡献。

我们要取出区间内最大的 $k$ 个偶数，其中 $k$ 为区间内 $1$ 的个数与偶数个数的最小值，也可以表示成 $k=\min(cnt_1,cnt_{\text{even}})$。然后让 $1$ 与这些偶数异或合并后再乘入答案中。

但是暴力做肯定会超时，我们考虑优化。可以上一颗主席树，版本 $i$ 存前 $i$ 个数中偶数的信息，包括偶数个数，偶数乘积和偶数加一后的乘积。此时已经基本解决了。时间复杂度 $O((n+q)\log V)$。$V$ 为 $a_i$ 值域。

但是注意到数据范围中的 $V<2^{29}$ 和 $V<2^{30}$ 有什么区别。为什么要特别设两档呢？原因在于模数为 $998244353$，刚好 $2^{29}<998244353<2^{30}$。这告诉我们，$a_i$ 可能大于模数。这在求逆元的时候要小心（前缀做除法要用），也就是说，如果 $a_i=998244353$，那么 $a_i^{-1}$ 不存在。还有就是如果 $a_i=998244352$，那么 $(a_i+1)^{-1}$ 也不存在。相比之下，后者为偶数，要更重视。

于是这题就做完了。
## 代码
代码可能有不必要的多余，请谨慎阅读。
::::info[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5,mod=998244353;
int n,q,a[N],rt[N],tot,pos=-1;
int none[N],one[N],del[N],last[N],pre[N],Inv[N];
vector<int> vec;
struct node{int l,r,cnt,mul,rep;}tree[N*32];
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1) ans=1ll*ans*a%mod;
		a=1ll*a*a%mod,b>>=1;
	}
	return ans;
}
int inv(int x){return qpow(x,mod-2);}
int update(int pp,int l,int r,int x,int val){
	int p=++tot;
	tree[p]=tree[pp];
	if(l==r){
		tree[p].cnt=tree[pp].cnt+1;
		tree[p].mul=1ll*tree[pp].mul*val%mod;
		int f=(val+1)%mod;
		if(f==0) tree[p].rep=0;
		else tree[p].rep=1ll*tree[pp].rep*f%mod;
		return p;
	}
	int mid=l+r>>1;
	if(x<=mid) tree[p].l=update(tree[p].l,l,mid,x,val);
	else tree[p].r=update(tree[p].r,mid+1,r,x,val);
	int ls=tree[p].l,rs=tree[p].r;
	tree[p].cnt=tree[ls].cnt+tree[rs].cnt;
	tree[p].mul=1ll*tree[ls].mul*tree[rs].mul%mod;
	tree[p].rep=1ll*tree[ls].rep*tree[rs].rep%mod;
	return p;
}
pair<int,int> query(int u,int v,int l,int r,int k){
	if(k==0) return {1,1};
	if(l==r){
		int val=vec[l-1];
		int base=qpow(val%mod,k);
		int f=(val+1)%mod;
		int rep=(f==0?0:qpow(f,k));
		return {base,rep};
	}
	int mid=l+r>>1;
	int lu=tree[u].l,lv=tree[v].l;
	int leftCnt=tree[lu].cnt-tree[lv].cnt;
	if(k<=leftCnt) return query(lu,lv,l,mid,k);
	else{
		int leftMul=1ll*tree[lu].mul*inv(tree[lv].mul)%mod;
		int leftRep=1ll*tree[lu].rep*inv(tree[lv].rep)%mod;
		auto right=query(tree[u].r,tree[v].r,mid+1,r,k-leftCnt);
		return {1ll*leftMul*right.first%mod,1ll*leftRep*right.second%mod};
	}
}
int get(int l,int r){
	if(last[r]>=l) return 0;
	return 1ll*pre[r]*Inv[l-1]%mod;
}
signed main(){
	scanf("%d%d",&n,&q);
	pre[0]=Inv[0]=1;
	for(int i=1;i<=n;i++){
		scanf("%d",a+i);
		none[i]=none[i-1]+(a[i]!=0);
		one[i]=one[i-1]+(a[i]==1);
		del[i]=del[i-1]+(a[i]==mod-1);
		if(a[i]>=2&&a[i]%2==0) vec.push_back(a[i]);
		last[i]=last[i-1];
		pre[i]=pre[i-1];
		if(a[i]==mod) last[i]=i;
		if(a[i]>=2&&a[i]!=mod) pre[i]=1ll*pre[i-1]*a[i]%mod;
		Inv[i]=inv(pre[i]);
	}
	sort(vec.begin(),vec.end());
	vec.erase(unique(vec.begin(),vec.end()),vec.end());
	int m=vec.size();
	if(m>0){
		auto it=lower_bound(vec.begin(),vec.end(),mod-1);
		if(it!=vec.end()&&(*it)==mod-1) pos=it-vec.begin()+1;
	}
	tree[0]={0,0,0,1,1};
	for(int i=1;i<=n;i++){
		rt[i]=rt[i-1];
		if(a[i]>=2&&a[i]%2==0){
			int now=lower_bound(vec.begin(), vec.end(),a[i])-vec.begin()+1;
			rt[i]=update(rt[i-1],1,m,now,a[i]);
		}
	}
	while(q--){
		int l,r;scanf("%d%d",&l,&r);
		if(none[r]-none[l-1]==0){printf("0\n");continue;}
		int P=get(l,r);
		int k=min(one[r]-one[l-1],tree[rt[r]].cnt-tree[rt[l-1]].cnt);
		int repS=1,mulS=1;
		if(k>0){
			auto res=query(rt[r],rt[l-1],1,m,k);
			mulS=res.first,repS=res.second;
		}
		int ans=0;
		if(P!=0&&repS!=0) ans=1ll*P*repS%mod*inv(mulS)%mod;
		printf("%d\n",ans);
	}
	return 0;
}
```
::::
撒花！
