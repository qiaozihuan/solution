[$\text{Link}$](https://www.luogu.com.cn/problem/P16434)

难铜选手补题来了。

## Subtask2
发现值域是 $3$，且 $N=3$，很自然的想到用 $(1,2,3)$ 来做。

讨论 $3$ 种情况：
$$
(1,1,2,3)\\
(1,2,2,3)\\
(1,2,3,3)
$$
显然可以比较 $(0,1)$ 和 $(2)$ 来区分 $3$ 种情况，这种做法在之后会很有启发性。

比较悲伤的是赛时我采用了比较中间两个数和边上两个数的方法。当然这个做法也是对的，只是似乎违背了出题人引导正解的意愿，如果有和这个相关的做法可以在评论分享一下。

## Subtask3
观察到操作次数为 $\log W$，$N$ 略大于 $\log W$。

如果我们能够拼出所有数，我们就可以二分，那我们先把序列中放上所有 $2^k$。

现在问题是我们不知道要找的那块蛋糕在哪里。

如果对于一个位置 $k$，它在要找的数前面，那么有 $\sum_{i=0}^k a_i=2^{k+1}-1$。


考虑再塞一个 $1$，这样所有在要找的位置前面的数都等于它上一位的前缀和。

令要找的数为 $x$，确定位置之后二分需要 $\log x$ 次操作，则我们有 $\log W-\log x$ 次操作可以拿来找位置，直接从倒数第二个位置开始找，当找到了第一个等于它上一位前缀和的数，就说明它下一个就是我们要找的数，之后直接二分即可。

Subtask1 可以直接用这个跑过去。
## Subtask4
发现 $K=\lceil \log_3 W \rceil$，$W+200>3^7$，每个询问有三种返回值，考虑从高到低确定 $x$ 三进制下的每一位。

为方便下面下标从一开始，实现的时候多塞个 $1$ 即可。

把所有 $1$ 到 $3^7$ 的数全部放一个。

回想 Subtask2 的做法，假设现在是最高位，考虑三等分点 $3^6$，$2\times 3^6$ 和边界 $3\times3^6$。

类似 Subtask2，根据 $x$ 的最高位，这三个数有三种情况，询问前两个数和第三个数即可。

假设现在已经确定的前几位的值是 $p$，正在确定第 $k$ 位，凑出确定的位置的值的集合为 $S$，比较 $(p+3^k,p+2\times3^k)$ 和 $(p+3\times3^k)\cup S$ 就和最高位的情况一致了。

## Code
```cpp
#include<bits/stdc++.h>
int compare_tastiness(std::vector<int> S1, std::vector<int> S2);
using namespace std;
#define pb emplace_back
int n,opt=3,p3[10];
std::vector<int> bake_cakes(int N, int W, int K){
	n=N;
	vector<int>vec;
	if(n==3&&W==3&&K==1)opt=2;
	else if(n==3000&&W==2000&&K==7)opt=1;
	if(opt==1){
	  vec.pb(1);
	  p3[0]=1;
	  for(int i=1;i<10;++i)p3[i]=p3[i-1]*3;
	  for(int i=1;i<=p3[7];++i)vec.pb(i);
	}
	else if(opt==2){
	  vec.pb(1);
	  vec.pb(2);
	  vec.pb(3);
	}
	else{
	  int limit=1;
	  vec.pb(1);
	  while(limit<=W){
		vec.pb(limit);
		limit<<=1;
	  }
	}
	return vec;
}
//compare_tastiness
int find_tastiness(int m, int W, int K){
	vector<int>vec1,vec2,p;
	if(opt==1){
	  int x=0;
	  for(int k=6;k>=0;--k){
		vec1=p,vec2.clear();
		vec1.pb(x+3*p3[k]);
		vec2.pb(x+2*p3[k]);
		vec2.pb(x+p3[k]);
		int val=compare_tastiness(vec2,vec1);
		//3^6 2*3^6 3*3^6-1
		//3^6 2*3^6-1 3*3^6-1
		//3^6-1 2*3^6-1 3*3^6-1
		if(!val){
		  p.pb(p3[k]);
		  x+=p3[k];
		}
		else if(val==1){
		  p.pb(p3[k]<<1);
		  x+=p3[k]<<1;
		}
	  }
	  return x;
	}
	else if(opt==2){
	  //1 1 2 3
	  //1 2 2 3
	  //1 2 3 3
	  vec1.pb(0);
	  vec2.pb(1);
	  vec2.pb(2);
	  vec1.pb(3);
	  return compare_tastiness(vec2,vec1)+2;
	}
	else{
	  int l=1,r=W,pos=0;
	  for(int i=m-1;i>=0;--i){
		vec1.clear(),vec2.clear();
		for(int j=0;j<i;++j)vec1.pb(j);
		vec2.pb(i);
		if(i<=1||!compare_tastiness(vec1,vec2)){
		  pos=i+1;
		  r=min(r,1<<i);
		  l=1<<(i-1);
		  break;
		}
	  }
	  for(int i=1;i<=m;++i){
		if(i==pos)continue;
		p.pb(i);
	  }
	  vec2.clear();
	  vec2.pb(pos);
	  while(l<=r){
		if(l==r)return l;
		int mid=(l+r)>>1;
		vec1.clear();
		for(int k=__lg(mid);k>=0;--k){
		  if((mid&(1<<k)))
			vec1.pb(p[k]);
		}
		int val=compare_tastiness(vec2,vec1);
		if(!val)return mid;
		if(val==-1)r=mid-1;
		else l=mid+1;
	  }
	  return l;
	}
}
```
