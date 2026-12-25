## [题目传送门](https://www.luogu.com.cn/problem/P17300)
## 题意简述
给定可重集合 $S$，一次操作：任选子集 $S'$，删除 $S'$ 中全部元素，加入 $\text{mex}(S')$。
求最少操作次数，使集合变成 $\{k\}$，答案对 $998244353$ 取模。

> $\text{mex}$：集合中未出现的最小非负整数；$\text{mex}(\emptyset)=0$。

## 结论
最后一步一定是选出全集，令 $\text{mex}=k$，直接变成 $\{k\}$。
问题等价：**最少操作构造集合 $T$ 满足 $\text{mex}(T)=k$，总答案 = 构造代价 + 1**。

$\text{mex}(T)=k$ 的充要条件：$0,1,\dots,k-1$ 在 $T$ 中全部至少出现一次。

### 特殊边界
1. 初始集合就是 $\{k\}$：答案 $0$。
2. 原集合已经包含全部 $0\sim k-1$，并且存在元素 $k$：答案 $2$。

## 算法思路
1. 分类：把 $<k$ 的元素存入数组 $b$；标记是否存在等于 $k$ 的元素。大于 $k$ 的元素不参与构造 $0\sim k-1$。
2. 将 $b$ 排序，末尾插入 $k$ 作为哨兵。正向遍历，用 $2^x$ 累加基础方案贡献。
3. 倒序从 $k$ 向 $0$ 扫描，维护有效副本上限 $lm$。同一个数字多余副本无法用于构造上层数字，扣除无效贡献。
    - $lm$：当前层最多能使用的有效副本数量
    - $d$：相邻两个数之间的空缺长度，空缺过大直接限制上限为 $n$，防止溢出
    - $lm = lm\times 2 - u$，$u$ 为本层实际使用的副本数
4. 按特判输出，否则输出 $(s+1)\bmod 998244353$。

## 考虑一下可怜的复杂度
每组排序 $O(c\log c)$，所有测试数据满足 $\sum n \le 5\times10^5$。

## AC Code
```c++
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+5;
const ll mod=998244353;

ll ksm(ll x){
	ll r=1,b=2;
	while(x){
		if(x&1)r=r*b%mod;
		b=b*b%mod;
		x>>=1;
	}
	return r;
}

int n;
ll a[N],b[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int t;cin>>t;
	while(t--){
		ll k;
		cin>>n>>k;
		bool f=0,g=1;
		int c=0;ll s=0;
		for(int i=1;i<=n;i++){
			cin>>a[i];
			if(a[i]<k)b[++c]=a[i];
			else if(a[i]==k)f=1;
		}
		if(n==1&&a[1]==k){
			cout<<"0\n";
			continue;
		}
		sort(b+1,b+c+1);
		b[++c]=k;
		s=(s+(ksm(b[1])-1+mod)%mod)%mod;
		for(int i=1;i<c;){
			int j=i;
			while(j<c&&b[j]==b[j+1])j++;
			ll l=b[i],r=b[j+1];
			s=(s+(ksm(r)-ksm(l+1)+mod)%mod)%mod;
			if(r-l!=1)g=0;
			i=j+1;
		}
		ll lm=1,ls=k;
		for(int i=c-1;i>=1;){
			int j=i;
			while(j>1&&b[j]==b[j-1])j--;
			ll ln=i-j+1,v=b[i];
			int d=ls-v-1;
			if(d>=20)lm=n;
			else lm=min((ll)n,lm*(1ll<<d));
			ll u=min(ln,lm);
			s=(s-(u-1)*ksm(v)%mod+mod)%mod;
			lm=lm*2-u;ls=v;
			i=j-1;
		}
		if(g&&f&&b[1]==0)cout<<"2\n";
		else cout<<(s+1)%mod<<"\n";
	}
	return 0;
}
```
### 代码无毒，放心食用
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/7cpzt48t.webp)

求求管理员大大给通过吧o(╥﹏╥)o
