可爱数位 dp 题捏。

---

显然的，问题可以转化为下面两个问题。

1. $[l,r]$ 中有多少个数满足数码 $k$ 的数量大于等于其他数码的数量。

2. $[l,r]$ 中有多少个数满足数码 $k_1$ 的数量等于数码 $k_2$ 的数量且该数中只含数码 $k_1,k_2$。

---

对于第一个问题，我们只需要记录 $cnt_1$ 与 $cnt_2$，分别表示数码 $k$ 的数量与其他数码的数量。

```cpp
//lm 表示该位是否有限制，f 表示是否没有前导零
ll dfs1(int x,int cnt1,int cnt2,int k,int lm,int f){
	if(!x)return cnt1&&cnt1>=cnt2;//需要满足数码 $k$ 的数量大于等于其他数码的数量，并且这个数码还必须出现过
	if(!lm&&f&&~dp[x][cnt1][cnt2])return dp[x][cnt1][cnt2];//记忆化
	int maxc=lm?num[x]:9;ll ret=0;
	for(int i=0;i<=maxc;i++)ret+=dfs1(x-1,cnt1+(i==k&&(f||i)),cnt2+(i!=k&&(f||i)),k,lm&&i==maxc,f||i);
    //lm&&i==maxc 表示是否有限制，即本身有限制且本位已经取到最大了
    //f||i 表示没有前缀零，即本身就没有前缀零或者本身有前缀零但当前的数字非零
	return !lm&&f&&(dp[x][cnt1][cnt2]=ret),ret;//如果没有限制且没有前导零，就记下答案
}
```

---

为什么只记录第一个问题不行呢？

易举出反例：$1122$。

在我们的代码中，该数在 $k=1$ 时会被统计一次，在 $k=2$ 时会被再次统计。

所以我们要将这种数的重复贡献减掉，这也就是我们的第二个问题。

这类数的特征是只由两个数码组成并且两个数码出现次数相等。

记录 $cnt_1$ 与 $cnt_2$，分别表示数码 $k_1$ 的数量和数码 $k_2$ 的数量。

```cpp
//lm 与 f 的意义同上
ll dfs2(int x,int cnt1,int cnt2,int k1,int k2,int lm,int f){
	if(!x)return cnt1&&cnt1==cnt2;//需要满足二者数量相等，且出现过
	if(!lm&&f&&~dp[x][cnt1][cnt2])return dp[x][cnt1][cnt2];//记忆化
	int maxc=lm?num[x]:9;ll ret=0;//下面把循环展开了，不展开也是可以的
 	if(k1<=maxc)ret+=dfs2(x-1,cnt1+(f||k1),cnt2,k1,k2,lm&&k1==maxc,f||k1);//该位取 k1 的贡献
 	if(k2<=maxc)ret+=dfs2(x-1,cnt1,cnt2+(f||k2),k1,k2,lm&&k2==maxc,f||k2);//该位取 k2 的贡献
 	if(k1&&k2&&!f)ret+=dfs2(x-1,cnt1,cnt2,k1,k2,0,f);//该位有前导零，取 0，需要 k1!=0 且 k2!=0 的原因是防止与上面产生重复贡献
	return !lm&&f&&(dp[x][cnt1][cnt2]=ret),ret;//如果没有限制且没有前导零，就记下答案
}
```

---

贴一下完整代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll l,r,len,num[20],dp[20][20][20];
//lm 表示该位是否有限制，f 表示是否没有前导零
ll dfs1(int x,int cnt1,int cnt2,int k,int lm,int f){
	if(!x)return cnt1&&cnt1>=cnt2;//需要满足数码 $k$ 的数量大于等于其他数码的数量，并且出现过
	if(!lm&&f&&~dp[x][cnt1][cnt2])return dp[x][cnt1][cnt2];//记忆化
	int maxc=lm?num[x]:9;ll ret=0;
	for(int i=0;i<=maxc;i++)ret+=dfs1(x-1,cnt1+(i==k&&(f||i)),cnt2+(i!=k&&(f||i)),k,lm&&i==maxc,f||i);
    //lm&&i==maxc 表示是否有限制，即本身有限制且本位已经取到最大了
    //f||i 表示没有前缀零，即本身就没有前缀零或者本身有前缀零但当前的数字非零
	return !lm&&f&&(dp[x][cnt1][cnt2]=ret),ret;//如果没有限制且没有前导零，就记下答案
}
//lm 与 f 的意义同上
ll dfs2(int x,int cnt1,int cnt2,int k1,int k2,int lm,int f){
	if(!x)return cnt1&&cnt1==cnt2;//需要满足二者数量相等且出现过
	if(!lm&&f&&~dp[x][cnt1][cnt2])return dp[x][cnt1][cnt2];//记忆化
	int maxc=lm?num[x]:9;ll ret=0;//下面把循环展开了，不展开也是可以的
 	if(k1<=maxc)ret+=dfs2(x-1,cnt1+(f||k1),cnt2,k1,k2,lm&&k1==maxc,f||k1);//该位取 k1 的贡献
 	if(k2<=maxc)ret+=dfs2(x-1,cnt1,cnt2+(f||k2),k1,k2,lm&&k2==maxc,f||k2);//该位取 k2 的贡献
 	if(k1&&k2&&!f)ret+=dfs2(x-1,cnt1,cnt2,k1,k2,0,f);//该位有前导零，计算取 0 的贡献，需要 k1!=0 且 k2!=0 的原因是防止与上面产生重复贡献
	return !lm&&f&&(dp[x][cnt1][cnt2]=ret),ret;//如果没有限制且没有前导零，就记下答案
}void calc(ll x){for(len=0;x;x/=10)num[++len]=x%10;}//数位拆分
ll solve1(ll x,int k){return calc(x),dfs1(len,0,0,k,1,0);}//第一个问题 [1,x] 的答案
ll solve2(ll x,int k1,int k2){return calc(x),dfs2(len,0,0,k1,k2,1,0);}//第二个问题 [1,x] 的答案
ll solve(ll x,ll ret=0){
	for(int i=0;i<=9;i++)memset(dp,-1,sizeof dp),ret+=solve1(x,i);//枚举数码，计算各个数码的贡献
	for(int i=0;i<=9;i++)for(int j=i+1;j<=9;j++)memset(dp,-1,sizeof dp),ret-=solve2(x,i,j);//枚举两个数码，去掉重复贡献
	return ret;
}int main(){return cin>>l>>r,cout<<solve(r)-solve(l-1),0;}
```

---

感谢 @[TLE_AK](https://www.luogu.com.cn/user/788951) 指出了代码中的细节错误，在数码没有出现的时候不能统计进答案，~~但是因为是前缀和相减所以就消掉了，没有影响~~。
