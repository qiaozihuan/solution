提供一个简单的做法。
放一下题目给的队列排列：
```
t = 0 | 0
t = 1 | 0 1
t = 2 | 1 0 2
t = 3 | 0 1 2 3
t = 4 | 1 2 0 3 4
t = 5 | 2 0 1 3 4 5
t = 6 | 0 1 3 2 4 5 6
t = 7 | 1 3 2 0 4 5 6 7
t = 8 | 3 2 0 4 1 5 6 7 8
t = 9 | 2 0 4 1 3 5 6 7 8 9
```
这个东西长得太丑了，我们稍微对它简化一下。
![](https://cdn.luogu.com.cn/upload/image_hosting/86cdu9sr.png)
将画线部分写成数列 $S = \{ 0,0,1,0,1,2,0,1,3,2,0,4,1,3,5,... \}$。若想要知道队列中某位置的值 $(t,id)$，当 $id$ 大于 $\lfloor t/2\rfloor$ 时，值为 $id$，否则就是 $S_{t+id}$。对于询问，我们首先把它转化成再 $S$ 上一段区间找值域内的数，然后再通过前缀和转化为计算“在 $S_{0\sim L}$ 内，$[0,a]$ 内的数有几个”

关于如何简单地描述数列 $S$，我们发现一个非零数字 $i$ 开始出现，也就是在队列中 $(t=2i-1,id=i)$ 的位置上，对应 $S$ 的下标是 $3(i-1)+2$。（特别地，$0$ 的起始位置在 $S$ 中的下标是 $0$。）对于一个 $S$ 下标 $x$ 上的数字，去计算它下一个出现的位置。在队列中，它先向左下移到 $(x,0)$，然后再被放到下一行的 $(x+1,\lfloor(x+1)/2\rfloor)$，也就是 $S$ 上的下标 $x+1+\lfloor(x+1)/2\rfloor$。它的增长速度大约是 $1.5$ 倍。

与向前跳相反，考虑让问题中的 $L$ 向后跳，反过来，可以计算每次跳过的起始点的跳到 $L$ 的跳跃次数，就知道出现次数了。具体可以看代码。

```cpp
#include <bits/stdc++.h>
using namespace std;

int TAT;
long long T, a, b, l, r, L, R;
long long Ans = 0;

long long calc(long long V,long long LEN){
	if(V < 0 || LEN < 0) return 0;
	if(LEN == 0) return 1;
	int s = 1;
	long long ret = 0;
	while(LEN){
		long long nxt, thelen;
		if(LEN % 3 == 2) {
			if((LEN-2)/3 <= V-1) ret += s;
			LEN = LEN-1;
		}
		
		if(LEN % 3 == 1) nxt = 2 * (LEN - 1) / 3, thelen = LEN - 2;
		if(LEN % 3 == 0) nxt = 2 * LEN / 3 - 1, thelen = LEN - 1;
		
		if(thelen > 0) {if(nxt+1 <= min((V-1)*3+2, thelen)) ret += 1ll * s * ((min((V-1)*3+2, thelen) - (nxt+1)) / 3 + 1);}
		else {ret += s + 1;}
		
		s++;
		LEN = nxt;
	}
	return ret;
}

int main(){
	
	scanf("%d",&TAT);
	
	while(TAT--){
		scanf("%lld%lld%lld%lld%lld",&a,&b,&l,&r,&T);
		
		long long thel = max(a, max(l, T/2+1));
		long long ther = min(b, r);
		if(thel <= ther) Ans = ther-thel+1;
		else Ans = 0;
		if(l > T/2) {
			printf("%lld\n",Ans);
			continue;
		}
		
		L = T + l;
		R = T + min(T/2, r);
		
		printf("%lld\n",Ans + (calc(b, R) - calc(a-1, R)) - (calc(b, L-1) - calc(a-1, L-1)));
	}
	
	return 0;
}
```
