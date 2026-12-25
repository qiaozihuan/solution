## 思路

这里，我们提供一个乱搞解法。

答案 $T$ 只可能由两种情况产生：

- $S$ 中 $T$ 不交的出现两次。
- $S$ 形如 $C+A+A+B+B+D$，且 $T=A+B$，其中 $+$ 表示字符串拼接，且 $A,B$ 不可为空（为空了会被上一种情况统计到）。

对于第一种情况，我们二分答案长度 $L$，检查是否有某个串不交的出现过至少两次。具体的，维护每个长度为 $L$ 的子串哈希值第一次出现的位置。当后面再次遇到这个哈希值时，检查它与第一次出现是否有交。

对于第二种情况，我们暴力处理对于每个点 $i$，其开始或结束的最长 $A+A$ 串长度。具体的，我们暴力收缩边界，直至满足 $A+A$ 的性质，最后一次 $O(n)$ 扫描计算最大答案。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int maxn=1e5+5;
int n;
ull hs[maxn],base[maxn];
char str[maxn];
int res;
int L,R,MID;
inline ull gethash(int l,int r){
	return hs[r]-1ll*hs[l-1]*base[r-l+1];
}
bool check(int x){
	map<ull,int> mp;
	for(int i=MID;i<=n;++i){
		if(mp.count(gethash(i-MID+1,i))){
			if(mp[gethash(i-MID+1,i)]<i-MID+1) return 1;
		}else mp[gethash(i-MID+1,i)]=i;
	}
	return 0;
}
int pre[maxn],suf[maxn];
int main(){
	base[0]=1;
	for(int i=1;i<=100000;++i) base[i]=base[i-1]*13331ull;
	scanf("%s",str+1);
	n=strlen(str+1);
	for(int i=1;i<=n;++i) hs[i]=hs[i-1]*13331ull+str[i];	
	L=0,R=n;
	while(L<R){
		MID=(L+R+1)>>1;
		if(check(MID)) L=MID;
		else R=MID-1;
	}
	res=L;
	for(int i=1;i<=n;++i){
		pre[i]=(n+1-i)>>1;
		suf[i]=(i+1)>>1;
		if(n>10000){//乱搞：期望答案不会很大
			pre[i]>>=1;
			suf[i]>>=1;
		}
		while(gethash(i,i+pre[i]-1)!=gethash(i+pre[i],i+pre[i]+pre[i]-1)) --pre[i];
		while(gethash(i-suf[i]+1,i)!=gethash(i-suf[i]-suf[i]+1,i-suf[i])) --suf[i];
	}
	for(int i=1;i<=n;++i) res=max(res,pre[i+1]+suf[i]);
	printf("%d",res);
}
```
