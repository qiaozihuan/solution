要是直接给出每次询问结果就好了，直接二分即可。

要是给的是询问的结果的乘积就好了，只需要记录一下符号的变化，还是一样做。

---

好吧于是她给了询问结果的和（的正负号）。

尝试继承上面想象中的做法，那么我们只能将加法转化为乘法。

这好像并不难，由于没法直接相乘，考虑求每个集合的乘积 $+1$ 的乘积。

直接展开，此处应有演草。

可以得出，每次新增一个集合求乘积时，都需要枚举先前每个集合所在的式子中与 $1$ 相乘还是与集合乘积相乘，那么第 $k$ 个集合所需询问次数为 $2^{k-1}$。

这里写一下式子或许更好理解？假设第 $i$ 个集合的乘积为 $a_i$，则前 $i$ 个集合后我们希望得到的 $Q_i=\prod\limits_{j=1}^i(a_j+1)$。

将相邻两项求差 $Q_i-Q_{i-1}=a_i\times\prod\limits_{j=1}^{i-1}(a_j+1)$。

所以询问方案显然，枚举先前每个集合是否统计即可。这就是题目允许询问有重复元素的集合的原因。

考虑能否二分解决，显然通过记录正负号变化，先前的区间不会产生影响。

而二分最坏层数为 $\lceil\log_2n\rceil$，所以还需要一些卡常。

发现我们统计第一个集合时，并不需要考虑前面剩下的 $Q$，所以不需要 $+1$，于是最坏询问次数降到了 $n$ 以内（等比数列求和可知）。

式子影响不大就不重推了。

---

注意若过程中出现 $Q=0$ 的情况需要特判符号变化。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+26;
int T,n,ql[maxn],qr[maxn],qtop,S,st[maxn],top;
char s[26];
inline int Query(){
	if(qtop==1){
		printf("? %d",qr[1]-ql[1]+1);
		for(int i=ql[1];i<=qr[1];i++)
			printf(" %d",i);
		putchar('\n');
		fflush(stdout);
		scanf("%s",s);
		return s[0]=='+'?1:(s[0]=='-'?-1:0);
	}
	S=1<<(qtop-2);
	for(int i=0;i<S;i++){
		printf("?");
		top=0;
		for(int k=ql[1];k<=qr[1];k++)
			st[++top]=k;
		for(int j=2;j<qtop;j++)
			if(i>>(j-2)&1)
				for(int k=ql[j];k<=qr[j];k++)
					st[++top]=k;
		for(int k=ql[qtop];k<=qr[qtop];k++)
			st[++top]=k;
		printf(" %d",top);
		for(int j=1;j<=top;j++)
			printf(" %d",st[j]);
		putchar('\n');
		fflush(stdout);
		scanf("%s",s);
	}
	return s[0]=='+'?1:(s[0]=='-'?-1:0);
}
inline void Solve(int l,int r,int op){
	if(!op){
		qtop=0;
		op=1;
	}
	if(l==r){
		printf("! %d\n",l);
		fflush(stdout);
		return ; 
	}
	int mid=l+r-1>>1,res;
	ql[++qtop]=l;
	qr[qtop]=mid;
	res=Query();
	if(res!=op)
		Solve(l,mid,res);
	else
		Solve(mid+1,r,op);
	return ;
}
int main(){
	scanf("%d",&T);
	while(T--){
		scanf("%d%*d%*d",&n);
		Solve(1,n,0);
	}
	return 0;
}
```
