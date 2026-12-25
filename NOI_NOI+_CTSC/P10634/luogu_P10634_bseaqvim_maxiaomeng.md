# 题意
给定两个字符串，两个字符串相等当且仅当只考虑**大小关系一致**，不考虑具体值时相等，用模式串匹配原串，求出现次数和位置。

# 做法
这题与 [P11705](https://www.luogu.com.cn/problem/P11705) 非常类似，因此可以使用类似做法：定义数组 $h_{i,j}$ 表示该字符串的第 $j$ 个字符是否为 $i$，是则为 $1$，否则为 $0$。

在 P11705 中，使用排序的方法可以忽略具体值，只保留等价关系，而此题中还要保留大小关系，即删除 $h$ 数组中不存在的字符对应的行（即全空行）后剩下的行对应相等。同样的，可以使用哈希实现，全空行的判断即判断哈希值是否为 $0$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define pr pair<signed,signed>
#define fi first
#define se second
#define endl '\n'
using namespace std;
const int N=100005,base1=1511,mod1=15112511,base2=863,mod2=25111511;
char s[N],t[N],T[N],P[N];
int n,m;
vector<pr>h[N]; // 使用 vector 以方便删除和比较
inline void findP(char T[], char P[], signed N, signed M){
	n=N,m=M;
	strcpy(s+1,T+1);
	strcpy(t+1,P+1);
	h[0]=vector<pr>(26,pr(0,0));
	int p1=1,p2=1;
	for(int i=0;i<m;i++){
		(p1*=base1)%=mod1;
		(p2*=base2)%=mod2;
	}
	vector<pr>z(27,pr(0,0));
	for(int i=1;i<=m;i++){ // 计算模式串哈希值
		for(int j=0;j<26;j++){
			z[j].fi=(z[j].fi*base1%mod1+(t[i]==j+1))%mod1;
			z[j].se=(z[j].se*base2%mod2+(t[i]==j+1))%mod2;
		}
	}
	z.erase(remove_if(z.begin(),z.end(),[](pr x){ // 使用 STL 中的 remove_if 函数删除哈希值为 0 的行
			return !x.fi&&!x.se;
	}),z.end());
	for(int i=1;i<=n;i++){ // 计算原串哈希值，同理
		h[i]=h[i-1];
		for(int j=0;j<26;j++){
			h[i][j].fi=(h[i][j].fi*base1%mod1+(s[i]==j+1))%mod1;
			h[i][j].se=(h[i][j].se*base2%mod2+(s[i]==j+1))%mod2;
			if(i>m)(h[i][j].fi+=mod1-p1*(s[i-m]==j+1)%mod1)%=mod1;
			if(i>m)(h[i][j].se+=mod2-p2*(s[i-m]==j+1)%mod2)%=mod2;
		}
	}
	for(int i=1;i<=n;i++){
		h[i].erase(remove_if(h[i].begin(),h[i].end(),[](pr x){
				return !x.fi&&!x.se;
		}),h[i].end());
	}
	int r=0;
	for(int i=m;i<=n;i++){ // 使用 vector 严格比较，既要求长度相等，也要求对应值相等
		if(h[i]==z)++r;
	}
	cout<<r<<'\n';
	for(int i=m;i<=n;i++){
		if(h[i]==z)cout<<i-m+1<<'\n';
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int _;
	cin>>n>>m>>_;
	for(int i=1;i<=n;i++){ // 这题字符串是用数组的形式输的，且值域为 [1,25]
		int z;
		cin>>z;
		T[i]=z;
	}
	for(int i=1;i<=m;i++){ // 还需输出开始位置
		int z;
		cin>>z;
		P[i]=z;
	}
	findP(T,P,n,m);
	return 0;
}
```
:::
