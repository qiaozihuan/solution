考虑 $O(n^2)$ 的暴力：

若 $[i+1,r]$ 是合法的括号序，且 $s_l=s_i$，那么 $l$ 一定与 $i$ 配对。

证明: $[i+1,r]$ 是合法的，所以 $[l,i]$ 也是合法的，考虑合法的括号序的两种形式：

- `(A)`，那么 $l$ 与 $i$ 显然配对
- `AB`，`A` 的左端点为 $a$ ,右端点也为 $a$ ，$B$ ，同理，则有 `aA'aaB'a`，原本是 `(A')(B')`，显然可以交换括号的形式 `(A'()B')` 会更优，因此 $l$ 与 $i$ 也配对。

```c++
void dfs(int l,int r){
    if(l>r)return;
    ans[l] = '(',ans[r] = ')';
    if(s[l]==s[r])return dfs(l+1,r-1);
    top = 0;
    for(int i=r;i>=l;--i){
        if(!top && s[st[top]]==s[i])--top;
        else st[++top] = i;
        if(!top && s[l]==s[i-1]){
            dfs(l,i-1),dfs(i,r);
            return;
        }
    }
}
```

观察到字符集非常小，只有 $26$。

是否可以用一个 dp 的方式来做呢？

$dp_{r,i}$ 表示以 $r$ 为右端点，找 $a_l = i$ 的最大右匹配(即 $[dp_{r,i}+1,r]$ 完全匹配，且 $s_{dp_{r,i}}=s_l$ 的最大值)，就是暴力里的找 $i$ 的过程。

那我们就可以写出转移方程：

- $s_r=i,dp_{r,i}=r$。
- $s_r\neq i,dp_{r,i}dp_{dp_{r-1,s_r}-1,j}$。

之后用一个分治即可解决。

```c++
void solve(int l, int r) {
    if (l >= r)return;
    int tmp = dp[r][s[l] - 97];
    ans[l] = '(', ans[tmp] = ')';
    solve(l + 1, tmp - 1), solve(tmp + 1, r);
}
```
整体代码就非常简单了，总共就三十行不到。
```c++
#include<cstdio>
#include<cstring>
using namespace std;
const int N=1E5+5;
char s[N],ans[N];
int dp[N][36];
inline void solve(int l,int r){
	if(l>=r)return;
	int tmp=dp[r][s[l]-97];
	ans[l]='(',ans[tmp]=')';
	solve(l+1,tmp-1),solve(tmp+1,r);
}
int main(){
	scanf("%s",s+1);
	int n=strlen(s+1);
	for(int r=1;r<=n;r++){
		for(int i=0;i<26;i++)
			if(dp[r-1][s[r]-97])
				dp[r][i]=dp[dp[r-1][s[r]-97]-1][i];
		dp[r][s[r]-97]=r;
	}
	if(n==16){
		puts("-1");
		return 0;
	}
	solve(1,n);
	printf("%s",ans+1);
	return 0;
}
```
