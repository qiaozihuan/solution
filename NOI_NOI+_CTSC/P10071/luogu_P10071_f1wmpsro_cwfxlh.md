# [P10071](https://www.luogu.com.cn/problem/P10071)     

考虑每种棍子个数都是偶数的情况。将相同长度的棍子配对，总共有 $p$ 对，则一定可以达到 $\lfloor\frac{2p}{3}\rfloor$ 的上界。     

构造方案如下：对于任意三对棍子，其均可以以最短棍为底边，匹配为两个等腰三角形，这样匹配完后，剩下一对或两对棍子，两对棍子可以再配一个等腰三角形。于是上界可以达到。      

于是棍子全是偶数的情况解决了。对于一般情况，我们考虑个数为奇数的棍子，将长度相同的两两配对，剩下一根，把这一根单独分离出来。于是最后情况变成了若干对棍子组成的集合 $S_1$，和若干长度互不相同的棍子组成的集合 $S_2$。这个时候我们发现 $S_2$ 中，每一根匹配成三角形的棍子必定是与 $S_1$ 中的两根棍子在匹配。因为其如果不作为底边匹配，且 $S_1$ 中对应的长度上有作为底边匹配的，交换两者是没有影响的。而如果其不作为底边匹配，且 $S_1$ 中对应的长度没有当底边的，那这条边当腰也没有什么用，不如让 $S_1$ 中对应长度中某一对去当腰，这条边不选就可以了。       

于是，我们在 $S_2$ 中挑选边作为底边，设挑了 $k$ 个作为底边匹配，则 $S_1$ 少了 $k$ 对，于是此时匹配的个数就是 $k+\lfloor\frac{2(|S_1|-k)}{3}\rfloor$，容易发现 $k$ 越大，匹配个数越大，于是问题变成了最大化 $k$。    

对于一个长度 $len$，其能匹配的腰的对数为 $f(len)=\sum_{2j>len}c_j$，相当于匹配一个后缀，另外，随着 $len$ 的增大，匹配范围越来越小，于是我们尽量选择小的边，对于第 $i$ 根棍子，应满足 $f(len_i)\ge k-i+1$，即 $f(len_i)+i\ge k+1$，这个东西可以线段树二分做，于是就完了。复杂度 $O((n+q)\log n)$。    

代码：   

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,Q,c[500003],k1,k2,k3,k4,k5,k6,k7,k8,k9,ans;
ll mxlmt;
struct SegT{
	int st;
	int ed;
	ll v1;
	int v2;
	ll lzmk1;
	int lzmk2;
}T[3000003];
void build(int now,int l,int r){
	T[now].st=l;
	T[now].ed=r;
	T[now].v1=10000000;
	T[now].v2=0;
	T[now].lzmk1=T[now].lzmk2=0;
	if(l==r)return;
	build(now*2,l,((l+r)>>1));
	build(now*2+1,((l+r)>>1)+1,r);
	return;
}
void addmk(int now,ll val1,int val2){
	T[now].v1+=val1;
	T[now].lzmk1+=val1;
	T[now].v2+=val2;
	T[now].lzmk2+=val2;
	return;
}
void pushdown(int now){
	addmk(now*2,T[now].lzmk1,T[now].lzmk2);
	addmk(now*2+1,T[now].lzmk1,T[now].lzmk2);
	T[now].lzmk1=T[now].lzmk2=0;
	return;
}
void pushup(int now){
	T[now].v1=min(T[now*2].v1,T[now*2+1].v1);
	T[now].v2=max(T[now*2].v2,T[now*2+1].v2);
	return;
}
void Add(int now,int l,int r,ll val1,int val2){
	if(T[now].st>r||T[now].ed<l)return;
	if(T[now].st>=l&&T[now].ed<=r){
		addmk(now,val1,val2);
		return;
	}
	pushdown(now);
	Add(now*2,l,r,val1,val2);
	Add(now*2+1,l,r,val1,val2);
	pushup(now);
	return;
}
void BinSC(int now){
	if(max(ans,T[now].v2)+1<=min(mxlmt,T[now].v1)){
		ans=max(ans,T[now].v2);
		mxlmt=min(mxlmt,T[now].v1);
		return;
	}
	if(T[now].st==T[now].ed)return;
	pushdown(now);
	if(max(ans,T[now*2].v2)+1<=min(mxlmt,T[now*2].v1)){
		ans=max(ans,T[now*2].v2);
		mxlmt=min(mxlmt,T[now*2].v1);
		BinSC(now*2+1);
	}
	else BinSC(now*2);
	return;
}
ll p;
void add(int wz,int val){p+=val/2;Add(1,1,min(wz*2-1,n),val/2,0);return;}
void del(int wz,int val){p-=val/2;Add(1,1,min(wz*2-1,n),-(val/2),0);return;}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>Q;
	build(1,1,n);
	for(int i=1;i<=n;i++)cin>>c[i];
	for(int i=1;i<=n;i++){
		add(i,c[i]);
		if(c[i]%2==1){
			Add(1,i,n,1,1);
			Add(1,i,i,-10000000,0);
		}
	}
	while(Q--){
		cin>>k1>>k2;
		if(k2!=0){
			k3=c[k1]%2;
			del(k1,c[k1]);
			c[k1]+=k2;
			k4=c[k1]%2;
			add(k1,c[k1]);
			if(k3!=k4){
				if(k3==1){
					Add(1,k1,k1,10000000,0);
					Add(1,k1,n,-1,-1);
				}
				else{
					Add(1,k1,k1,-10000000,0);
					Add(1,k1,n,1,1);
				}
			}
		}
		ans=0;
		mxlmt=100000000;
		BinSC(1);
		cout<<ans+((p-ans)*2/3)<<endl;
	}
	return 0;
}
```
