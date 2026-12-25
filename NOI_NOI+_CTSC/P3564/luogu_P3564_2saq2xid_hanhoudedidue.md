## 前言：
	
   考试考了这道，觉得蛮简单的，随便糊几下就过去了。考完一看竟然是个紫的，~~并且代码还踩爆标算~~，便来水篇题解。

## 题目大意：
	
   题意很简单啊，给出一个只包含 $\texttt{p}$ 和 $\texttt{j}$ 的字符串，找出一个最长的字串，使得不管从前往后还是从后往前数，过程中 $\texttt{p}$ 的个数不少于 $\texttt{j}$ 的个数。
   
## 分析：

我们发现，答案子串头和尾一定都是一段 $\texttt{p}$。从前往后遍历，我们往后推会发现若上一次的答案子串已经判完了，则之前的与这次的毫无关系，所以我们可以从前往后扫，看每次的最大长度，取最大值然后清空接着往后面扫。

现在想想怎么看每次的最大长度。如果我们只有一个从前往后 $\texttt{p} \ge \texttt{j}$ 这一个条件的话，只需要正面扫，用 $sum1$ 记录 $\texttt{p}$ 的个数，用 $sum2$ 记录 $\texttt{j}$ 的个数，若 $sum1 < sum2$ 则跳出，记录一下长度取最大值，然后清空 $sum1$ 和 $sum2$，再往后扫即可。

现在就只剩一个额外的条件了。我们同样也可以用 $s1$ 和 $s2$ 分别记录从后面数 $\texttt{p}$ 和 $\texttt{j}$ 的个数，扫的时候若 $s2 > s1$ 则用 $k$ 记录一下位置，若 $s2 \le s1$，则将 $s1,s2$ 均赋值为 $0$，并且将 $k$ 清空。若到最后 $s2$ 仍大于 $s1$ 则将 $i$ 跳回到 $k$。不难证明做法是正确的。

最后来证明前一个答案子串与后面的毫无关系：采用反证法：若有关系，则该子串与前一个有公共部分，但根据扫的过程和题目限制，包含这一段的答案是严格不优于前面的。所以后面的答案与前一个子串毫无关系。

时间复杂度很玄幻，约为 $O(n)$，几乎卡不掉，并且根据对拍一小时七百多万组证明其正确性。求大佬来卡。

## 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int f=1,x=0;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
	return f*x;
}
inline void print(int x){
	if(x<0) {putchar('-');print(-x);return;}
	if(x>9) print(x/10);putchar(x%10+'0');
}
const int N=1e6+5;
int l,r,n,sum1,sum2,s1,s2,ans,k;
char a[N];
signed main(){
	freopen("salad.in","r",stdin);
	freopen("salad.out","w",stdout);
	n=read();l=1,r=n;
	for(int i=1;i<=n;i++) a[i]=getchar();
	while(a[r]=='j') r--;
	while(l<=r){
		while(a[l]=='j') l++;
		int i,k=-1;
		sum1=0,sum2=0;
		for(i=l;i<=r;i++){
			if(a[i]=='p') sum1++,s1++;
			else sum2++,s2++;
			if(sum2>sum1) break; 
			if(s1>=s2) s2=0,s1=0,k=i;
		}
		if(k!=-1) i=k;
		ans=max(ans,i-l+1);
		l=i+1;s1=s2=0; 
	}
	print(ans);
	return 0;
}
```
第一发交的时候竟然是最优解。如若有错欢迎来指出。

管理大大求过！
