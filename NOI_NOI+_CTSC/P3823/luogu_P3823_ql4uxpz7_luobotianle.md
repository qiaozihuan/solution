这道题的思路还是很显然的，由于 $k \le 50$，直接用链表暴力维护拆分合并，同时实时计算；而对于维护每种串的个数，用一个哈希表维护即可，最后乘起来就好了。由于 $c \le 1000$，总时间复杂度为 $O(nk + ck^2 + \sum |s|)$。

于是行云流水地用 1h 打完代码加调试，然后直接提交...

**TLE。**

嘶...复杂度没算错啊？

卡常！

于是又卡了半个小时常后，看着 92分 TLE on #24 #25 的代码，一个念头突然出现在我的脑海中：

**map** 模拟哈希表是 $O(logn)$ 的，**unordered_map** 极限情况甚至是 $O(n)$。

看了一圈题解，好像全是手写哈希表，蒟蒻之前一直用 map 水的啊怎么办...

上网找了一圈，发现了新的~~奇技淫巧~~STL：

**平板电视（pb_ds）**，里面自带哈希表和一堆别的数据结构，具体可以看[这里](https://oi-wiki.org//lang/pb-ds/)；

然后就把代码的 **unordered_map** 改成了 **gp_hash_table**，然后就成功~~水~~过了这道紫题。

附上本题中各 STL 的表现：
| STL | 结果 | 得分 |
| :-----------: | :-----------: | :-----------: |
| map | TLE | 60 |
| unordered_map | TLE | 92 |
| cc_hash_table | TLE | 96 |
| gp_hash_table | AC | 100 |

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
typedef unsigned long long ull;
const int N=1e6+5;
const int p=131;
const int mod=998244353;
char s[N][10],lson[105],ask[N];
ull n,m,op,x,y;
ull pp[N],hs[N],hs1[N];
ull nxt[N],pre[N];
gp_hash_table<ull,ull> cnt;
inline ull read(){
	ull x=0;
	char ch=getchar();
	while(!isdigit(ch))ch=getchar();
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return x;
}
inline void workhash(char s[],ull hs[],int len){
	hs[0]=0;
	for(int i=1;i<=len;i++)hs[i]=hs[i-1]*p+s[i];
}
inline ull gethash(ull l,ull r,ull hs[]){
	return hs[r]-hs[l-1]*pp[r-l+1];
}
inline void merge(ull x,ull y){
	nxt[x]=y;
	pre[y]=x;
	memset(lson,0,sizeof(lson));
	ull l=49,r=50;
	for(register int i=x;i&&l>=1;i=pre[i],l--)lson[l]=s[i][1];
	l++;
	for(register int i=y;i&&r<=98;i=nxt[i],r++)lson[r]=s[i][1];
	r--;
	workhash(lson,hs1,r);
	for(register int i=l;i<=49;i++){
		for(register unsigned int len=51-i;len<=min(50ull,r-i+1);len++){
			cnt[gethash(i,i+len-1,hs1)]++;
		}
	}
}
inline void split(ull x){
	y=nxt[x];
	nxt[x]=pre[y]=0;
	ull l=49,r=50;
	for(register int i=x;i&&l>=1;i=pre[i],l--)lson[l]=s[i][1];
	l++;
	for(register int i=y;i&&r<=98;i=nxt[i],r++)lson[r]=s[i][1];
	r--;
	workhash(lson,hs1,r);
	for(register int i=l;i<=49;i++){
		for(register unsigned int len=51-i;len<=min(50ull,r-i+1);len++){
			cnt[gethash(i,i+len-1,hs1)]--;
		}
	}
}
int main(){
	n=read();m=read();
	pp[0]=1;
	for(register int i=1;i<=N-1;i++)pp[i]=pp[i-1]*p;
	for(register unsigned int i=1;i<=n;i++){
		scanf("%s",s[i]+1);
		int len=strlen(s[i]+1);
		workhash(s[i],hs,len);
		cnt[gethash(1,len,hs)]++;
	}
	while(m--){
		op=read();
		if(op==1){
			x=read();y=read();
			merge(x,y);
		}
		else if(op==2){
			x=read();
			split(x);
		}
		else{
			scanf("%s",ask+1);
			x=read();
			int len=strlen(ask+1);
			workhash(ask,hs1,len);
			ull ans=1;
			for(register int i=x;i<=len;i++)ans=ans*cnt[gethash(i-x+1,i,hs1)]%mod;
			printf("%lld\n",ans);
		}
	}
	return 0;
}
```
