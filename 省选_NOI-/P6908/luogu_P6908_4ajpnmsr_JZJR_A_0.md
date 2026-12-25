（好像是题解区唯一一篇 DP？）

### 前置知识

* 动态规划

### 题意

给定字符串 $U$ 和 $n$ 个字符串 $C_i$，输出一种方案把 $n$ 个字符串染成可重排分成两组，使得每种颜色前一个是后一个的子序列，最后一个是 $U$ 的子序列。

### 观察

首先所有给出的 $C$ 都是 $U$ 的子序列，否则无解。

其次你会注意到如果两个相同长度的串，则一定在两个不同序列。

保证了 $C,U$ 两两不同，那同一个长度出现三次则一定不合法。

而长度为 $U$ 的 $C$ 显然不能存在。

显然可以将所有字符串按长度排序，越长的越可能包含其他串。

### 思考

这种双染色不是经典 `Trick` 吗？为啥其他题解都是啥小众做法。

记 $f_{i,j}$ 表示当前考虑第 $i$ 个，上一个与其颜色不同的是 $j$ 是否存在一组合法转移。

转移分 $f_{i,i-1},f_{i,j}$ 分别做即可，方案考虑倒着找。

朴素实现是 $O(n^3)$ 的。（事实上数据水到 `qoj` 错完这里 `AC` 了，万一暴力直接飞过去了呢？）

考虑答案的结构，显然合法的方案断点只有 $O(1)$ 个，容易把复杂度优化到 $O(n^2)$，不是很想写，看代码吧。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5000+5;
const int V=5000;
const int inf=1e9+7;
bitset<N>ok[N];
int n,f[N][N];
string U,S[N];
int lcnt[N],p[N];
inline bool check(string &S,string &T){
	int i=0,lenT=T.size();
	for(char c:S){
		while(i<lenT&&T[i]!=c)i++;
		if(i==lenT)return 0;
		i++;
	}
	return 1;
}
inline bool cmp(int x,int y){
	return S[x].size()>S[y].size();
}
int ans[2][N],s[2];
inline void solve(){
	cin>>n>>U;
	for(int i=1;i<=n;i++)cin>>S[i],p[i]=i,lcnt[S[i].size()]++;
	sort(p+1,p+n+1,cmp);
	for(int i=1;i<=V;i++){
		if(lcnt[i]&&i>=(int)U.size()){
			cout<<"impossible\n";
			return ;
		}
		if(lcnt[i]>2){
			cout<<"impossible\n";
			return ;
		}
		if(i<=n){
			ok[0][i]=1;
			if(!check(S[i],U)){
				cout<<"impossible\n";
				return ;
			}
		}
	}
	for(int i=1;i<n;i++){
		ok[i][i+1]=check(S[p[i+1]],S[p[i]]);
	}
	for(int i=1;i<=n;i++){
		ok[i][i]=1;int cnt=0;
		for(int j=i+2;j<=n;j++){
			if(ok[j-1][j]&ok[i][j-1])ok[i][j]=1;
			else {
				ok[i][j]=check(S[p[j]],S[p[i]]);
				cnt+=(ok[j-1][j]==0);
				if(cnt>1)break;
			}
		}
	}	
	f[1][0]=1;
	for(int i=2;i<=n;i++){
		for(int j=0;j<i-1;j++)f[i][i-1]|=f[i-1][j]&ok[j][i];
		if(ok[i-1][i])for(int j=0;j<i-1;j++)f[i][j]=f[i-1][j];
	}
	int j=-1;
	for(int i=0;i<n;i++){
		if(f[n][i]){j=i;break;}
	}
	if(j<0){
		cout<<"impossible\n";
		return ;
	}
	int i=n,col=0;
	while(i){
		ans[col][++s[col]]=i;
		if(i==j+1){
			i=j;col^=1;
			for(int k=0;k<j;k++){
				if(f[j][k]&&ok[k][j+1]){
					j=k;break;
				}
			}
		}
		else i--;
	}
	cout<<s[0]<<' '<<s[1]<<'\n';
	for(int i=1;i<=s[0];i++){
		cout<<S[p[ans[0][i]]]<<'\n';
	}
	for(int i=1;i<=s[1];i++){
		cout<<S[p[ans[1][i]]]<<'\n';
	}
}
signed main (){
	freopen("evolve.in","r",stdin);
	freopen("evolve.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int Case=1;//cin>>Case;
	while(Case--)solve();
	return 0;
}
```
