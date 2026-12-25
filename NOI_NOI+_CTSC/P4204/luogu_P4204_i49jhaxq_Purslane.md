# Solution

非常有趣的模型，其弱化版本在数学上被称为 $\rm Polya's \ urn \ scheme$。

$\rm Lemma$：本题中 $x_1,x_2,\dots,x_n$ 可以等价于 $1,2,\dots,n$。

为了证明 $\rm Lemma$，先证明一个小小的结论：

假设现在有一个状态 $\mathcal T$，则第一次操作选到某种颜色的概率和第二次操作选到这种颜色的概率是一样的。

设这种颜色在 $\mathcal T$ 中出现了 $x$ 次，$\mathcal T$ 中一共有 $S$ 个球。

那么第一次操作选到这种颜色的概率为 $\dfrac{x}{S}$。

第二次操作选到这种颜色的概率为：

- 第一次操作选到这种颜色，答案是 $\dfrac{x}{S} \cdot \dfrac{x+d}{S+d}$。
- 第一次操作没选到这种颜色，答案是 $\dfrac{S-x}{S} \cdot \dfrac{x}{S+d}$。

求和，得到还是 $\dfrac{x}{S}$。

不断调整，即可证明 $\rm Lemma$。

这道题就相当容易了，因为每一步都是确定的。

什么，还要高精度？似乎真的好久没写了。。。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e4+10;
int n,t,tot,flg[MAXN],a[MAXN],d,x,y[MAXN],lst[MAXN];
vector<int> pr;
void init(int mx) {
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i),lst[i]=i;
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1,lst[i*v]=v;
			if(i%v==0) break ;	
		}
	}
	return ;
}
multiset<int> fz,fm;
void insert(int val,int op) {
	if(op==1) {
		if(fm.find(val)!=fm.end()) return fm.erase(fm.find(val)),void();
		fz.insert(val);
	}
	else {
		if(fz.find(val)!=fz.end()) return fz.erase(fz.find(val)),void();
		fm.insert(val);
	}
	return ;
}
struct BigNum {vector<int> vc;};
BigNum operator *(BigNum A,int v) {
	int len=A.vc.size();
	ffor(i,0,len-1) A.vc[i]*=v;
	ffor(i,0,len-2) A.vc[i+1]+=A.vc[i]/10,A.vc[i]%=10;
	while(A.vc[A.vc.size()-1]>=10) A.vc.push_back(A.vc[A.vc.size()-1]/10),A.vc[A.vc.size()-2]%=10;
	return A;
}
void output(BigNum b) {
	reverse(b.vc.begin(),b.vc.end());
	for(auto v:b.vc) cout<<v;
	return ;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	init(20000);
	cin>>t>>n>>d;
	ffor(i,1,t) cin>>a[i],tot+=a[i];
	ffor(i,1,n) {
		cin>>x>>y[i];
		int u=tot;
		while(u!=1) insert(lst[u],2),u/=lst[u];
		u=a[y[i]];
		while(u!=1) insert(lst[u],1),u/=lst[u];
		a[y[i]]+=d,tot+=d;
	}
	BigNum a,b;
	a.vc.push_back(1),b.vc.push_back(1);
	for(auto v:fz) a=a*v;
	for(auto v:fm) b=b*v;
	output(a),cout<<"/",output(b);
	return 0;
}
```
