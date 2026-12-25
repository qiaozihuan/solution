赛时只会两只 $\log$，荣获 $80$ 分，不过觉得 $T=2$ 有意思，于是有了这篇题解。

### $T=1$

考虑拆位，我们从高到低考虑，一直到 $s$ 最高位，此刻我们发现为了让这一位都是 $1$，每个数是否异或 $s$ 都确定了。

于是就是要查询这一位为 $0$ 的数异或这个数与起来和其它数与起来的值。

我赛时用 st 表大力维护，做到 $O(q\log V+n\log n\log V)$，于是被卡了。

一些方法是你注意到查询次数少，预处理次数多，你可以换成线段树。

不过你还可以进一步观察，考虑更低位如果这一位 $s$ 这一位是 $0$，那么无法改变，否则就要求这一位情况和 $s$ 最高位情况完全相同，于是可以异或哈希计算。

复杂度 $O((n+q)\log V)$，空间精细实现做到 $O(n+q)$。

### $T=2$

这个真有意思。

首先考虑答案不超过区间或起来和 $s$ 或的结果。

考虑当 $r-l+1\ge32$ 时，我们考虑一定能取到这个上界，证明就是考虑先考虑 $s$ 没有的位，并且有数能取到，每个位可以选择一个数带走，并且也只需要一个数就能让这位能贡献，最后剩的数个数不低于 $s$ 中有的位个数，然后每个位依次考虑，每次随便选一个数，强制这一位是 $1$ 即可，于是都能贡献。

其实这里能缩小到 $5$，于是你就能暴力枚举了，不过不重要。

现在考虑 $r-l+1\le32$，首先去掉那些不在 $s$ 的位，这些位的贡献已经确定。

于是转化为特殊性质，$s$ 每一位都是 $1$，也就是给定若干个数，支持把一个数取反，要求或最大。

考虑判定能否取满怎么做？一个简单的想法就是容斥，钦定哪些位必须不贡献，然后问多少种取反方案可以达成，即可计算必须贡献的方案数。

考虑我们钦定的位数超过 $1$，此刻我们发现有方案的情况十分稀少，我们要求这些位出现情况完全相同。

于是启发我们每一位维护出现情况，去重合并贡献，于是此时我们计算方案数只需要钦定 $1$ 位即可，发现就是方案数就是数个数减去位数，也就是 $2^n-\log V$，我们判断是否大于 $0$，这也说明了 $n>5$ 必然有方案。

如果没有方案，那么就去掉合并后总贡献最小的那一个即可。

总复杂度做到 $O(q\log n\log V)$ 到 $O(q\log V)$ 不等。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned int
int st[20][500009];
int n;
int a[500009];
int queryor(int l,int r){
	return st[__lg(r-l+1)][l]|st[__lg(r-l+1)][r-(1u<<__lg(r-l+1))+1];
}
void initor(int t,bool fl){
	if(t==32){
		for(int i=1;i<=n;i++)st[0][i]=a[i];
	}else{
		for(int i=1;i<=n;i++)st[0][i]=(((a[i]>>t)&1)==fl?a[i]:0u);
	}
	for(int j=1;j<__lg(n)+1;j++){
		for(int i=1;i<=n+1-(1u<<j);i++){
			st[j][i]=(st[j-1][i]|st[j-1][i+(1u<<(j-1))]);
		}
	}
}
void workor(){
	int q;
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	initor(32,0);
	
	unsigned long long anss;
	anss=0;
	pair<int,int> s[69];
	for(int t=1;t<=q;t++){
		int l,r,ss;
		cin>>l>>r>>ss;
		if(r-l+1>=32){
			anss+=1ull*t*(ss|queryor(l,r));
			continue;
		}
		int inn;
		inn=0;
		int ans;
		ans=0;
		s[0].first=0;
		for(signed j=31;j>=0;j--){
			if(ss&(1u<<j)){
				++inn;
				s[inn].second=(1u<<j);
				s[inn].first=0;
				for(int i=0;i<r-l+1;i++){
					if(a[i+l]&(1u<<j))s[inn].first|=(1u<<i);
				}
			}else{
				ans|=(1u<<j);
			}
		}
		
		sort(s+1,s+1+inn);
		int jnn;
		jnn=0;
		for(int i=1;i<=inn;i++){
			if(s[i].first!=s[jnn].first||i==1){
				s[++jnn]=s[i];
			}else{
				s[jnn].second|=s[i].second;
			}
		}
		inn=jnn;
		int mi;
		mi=(~0u)-ans;
		for(int i=1;i<=inn;i++)mi=min(mi,s[i].second);
		int po;
		po=(1u<<(r-l+1));
		for(int i=1;i<=inn;i++){
			po--;
		}
		int sum;
		sum=0;
		if(po){
			sum=(~0u)-ans;
		}else{
			sum=(~0u)-ans-mi;
		}
		ans&=queryor(l,r);
		ans+=sum;
		anss+=1ull*t*ans;
	}
	cout<<anss<<endl;
}
int queryand(int l,int r){
	return st[__lg(r-l+1)][l]&st[__lg(r-l+1)][r-(1u<<__lg(r-l+1))+1];
}
void initand(int t,bool fl){
	if(t==32){
		for(int i=1;i<=n;i++)st[0][i]=a[i];
	}else{
		for(int i=1;i<=n;i++)st[0][i]=(((a[i]>>t)&1)==fl?a[i]:(~0u));
	}
	for(int j=1;j<__lg(n)+1;j++){
		for(int i=1;i<=n+1-(1u<<j);i++){
			st[j][i]=(st[j-1][i]&st[j-1][i+(1u<<(j-1))]);
		}
	}
}
int an[500009];
int ls[500009];
int sl[500009];
int es[500009];
int el[500009];
int er[500009];
mt19937 rd(time(0));
int w[500009];
int f[500009]; 
void workand(){
	int q;
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		w[i]=rd();
	}
	initand(32,0);
	for(int i=1;i<=q;i++)cin>>el[i]>>er[i]>>es[i];
	for(int i=1;i<=q;i++){
		int l,r,s;
		l=el[i],r=er[i],s=es[i];
		if(s==0){
			an[i]=queryand(l,r);
		}
		ls[i]=queryand(l,r);
	}
	for(signed jj=31;jj>=0;jj--){
		int j;
		j=jj;
		for(int i=1;i<=n;i++){
			f[i]=f[i-1];
			if((a[i]>>j)&1)f[i]^=w[i];
		}
		for(int i=1;i<=q;i++){
			int l,r,s;
			l=el[i],r=er[i],s=es[i];
			if(s&&__lg(s)==j){
				an[i]=((ls[i]^(ls[i]&((1u<<j)-1)))|(1u<<j));
				sl[i]=(f[r]^f[l-1]);
				for(signed k=j-1;k>=0;k--){
					if(!((s>>k)&1)){if(ls[i]&(1u<<k))an[i]^=(1u<<k);
						//if((f[k][r]^f[k][l-1])==(f[j][r]^f[j][l-1]))an[i]^=(1u<<k);
					}
				}
			}
			if(s&&__lg(s)>j&&((s>>j)&1)){
				if((f[r]^f[l-1])==sl[i])an[i]^=(1u<<j);
			}
		}
	}
	
	
	unsigned long long ans;
	ans=0;
	for(int i=1;i<=q;i++){
		ans+=1ull*i*an[i];
	}
	cout<<ans<<endl;
}
signed main(){
	int T;
	cin>>T;
	if(T==1){
		workand();
	}else{
		workor();
	}
	return 0;
}
```
