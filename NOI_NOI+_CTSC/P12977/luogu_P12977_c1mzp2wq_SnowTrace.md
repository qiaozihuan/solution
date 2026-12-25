小常数好写好调做法，完全没卡常的最大点 250ms。

很容易发现求问号的位置的标号和实际上在骗哥们，因为回文串左半部分和右半部分相等，因此两边会互相抵消，如果枚举了回文中心就相当于只需要求问号的个数的和。

首先考虑如何刻画这个要求问号出现次数比其他字符出现次数多的限制，设 $pre_{1,i}$ 表示 $[1,i]$ 前缀中问号的个数，$pre_{2,i}$ 表示前缀中其他非问号字符的个数，限制相当于 $pre_{1,r}-pre_{1,l}\geq pre_{2,r}-pre_{2,l}$，移项后是二维偏序的形式，$pre_{1,r}-pre_{2,r}\geq pre_{1,l}-pre_{2,l}$。

然后考虑回文串的统计手法，我们尝试固定一个回文中心来统计，由于回文串前半段和后半段相等，因此我们不妨只关心后半段是否满足条件，也就是我们枚举回文中心 $i$，每个点有个回文半径 $p_i$，我们要求的就是左端点是 $i+1$，右端点在 $[i,i+p_i-1]$ 的子串（可以是空串）中有多少是合法的，以及它们串中问号个数的总和。

如果 $p_i$ 是一个随便给定的数组肯定不太好做，但是这里 $p_i$ 是回文半径，因此肯定存在一些性质。字符串题利用性质太难了，所以尝试直接魔改求回文半径的算法。

在 manacher 算法中，我们需要维护一个目前右端点最远的回文子串，设为 $[l,r]$，从前往后遍历 $i$，先在 $[l,r]$ 区间内找到 $i$ 的对称点，沿用这个对称点的信息，然后再尝试往外拓展，此时一次拓展会导致右端点（维护的那个 $r$）增加 1，因此这个算法是线性的。

在运行 manacher 算法的过程中进行讨论：

设 $i$ 在 $[l,r]$ 内的对称点是 $i'$，如果 $p_{i'}<r-i+1$，这意味着 $p_i = p_{i'}$，那么 $i$ 点直接继承 $i'$ 点的信息即可。

否则，以 $i$ 为中心的最长回文串的右端点一定 $\geq r$，我们需要求的就是左端点是 $i+1$，右端点在 $[i,r]$ 区间内的满足条件的串的信息。

这是很容易维护的，因为 $r$ 只增不减，$r$ 自增 1 时往数据结构里插入 $r$，在我们维护的数据结构上查询即可。

用树状数组维护，时间复杂度 $O(n\log n)$，但是很显然这个过不去 $n = 5\times10^6$。

设 $x_i = pre_{1,i}-pre_{2,i}$，则子串 $[l+1,r]$ 满足条件的要求是 $x_r\geq x_l$，但是注意到 $|x_i-x_{i-1}| \leq 1$，这说明每次我们查询（查询是后缀和）的位置距离差不超过 1，树状数组是不必要的，只需要写个移动指针的结构维护即可，复杂度线性。

感觉讲的挺抽象，建议配合代码理解。


```cpp
/*
魔改 manacher 算法。
*/
#include<bits/stdc++.h>
using namespace std;
#define lowbit(x) (x&(-x))
int cnt[10000005],pre[10000005],pre1[10000005],pi[10000005];
#define int long long
const int X = 5000001;
int n,m;
int sum[10000005],cc[10000005];
int l,r;//最长回文串
int L = 10000002,SUM = 0,SUMC = 0;
//莫队维护查询个数
char t[5000005],s[10000005];
void add(int pos){
	sum[pre[pos]+X] += pre1[pos];
	cnt[pre[pos]+X]++;
	if(pre[pos]+X>=L)SUM += pre1[pos],SUMC++;
}
void del(int pos){
	sum[pre[pos]+X] -= pre1[pos];
	cnt[pre[pos]+X]--;
	if(pre[pos]+X>=L)SUM -= pre1[pos],SUMC--;
}
void find(int p){
	while(L>p)--L,SUM+=sum[L],SUMC+=cnt[L];
	while(L<p)SUM-=sum[L],SUMC-=cnt[L],++L;
}
void work(){
	//维护 [i,r] 的点值
	for(int i = 1;i<=m;i++){
		if(s[i] == '#')pre[i] = pre[i-1],pre1[i] = pre1[i-1];
		else{
			if(s[i]=='?')pre[i] = pre[i-1]+1,pre1[i] = pre1[i-1]+1;
			else pre[i] = pre[i-1]-1,pre1[i] = pre1[i-1];
		}
	}
	for(int i = 1;i<=m;i++){
		if(s[i] == '#')del(i-1);
		if(i<=r){
			pi[i] = min(r-i+1,(int)pi[l+r-i]);
			if(pi[l+r-i]<r-i+1){cc[i] = cc[l+r-i];continue;}
		}else{
			pi[i] = 1;
			if(s[i]!='#')add(i);
		}
		while(i-pi[i]>=1 and i+pi[i]<=m and s[i-pi[i]] == s[i+pi[i]]){
			if(s[i+pi[i]]!='#')add(i+pi[i]);
			++pi[i];
		}
		l = i-pi[i]+1,r = i+pi[i]-1;
		int need = pre[i]+X+(s[i]!='?' and s[i]!='#');
		find(need);
		cc[i] = SUMC*(s[i] == '?')+(SUM-SUMC*pre1[i])*2;
	}
}
signed main(){
//	freopen("T589768_2.in","r",stdin);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n;
	for(int i = 1;i<=n;i++)cin >> t[i];
	m = 2*n-1;
	for(int i = 1;i<=n;i++)s[2*i-1] = t[i],s[2*i] = '#';
	work();
	__int128 ans =0 ;
	for(int i = 1;i<=m;i++){
		if(i%2 == 1){
			ans = (ans+(__int128)cc[i]*((i+1)/2));
		}else{
			ans = (ans+(__int128)cc[i]/2*(i+1));
		}
	}
	vector<int>p;
	while(ans)p.push_back(ans%10),ans/=10;
	for(int i=p.size()-1;i>=0;i--)cout << p[i];
	cout << endl;
	return 0;
}
```
