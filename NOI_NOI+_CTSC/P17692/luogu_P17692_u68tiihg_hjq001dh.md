# 题解：P17692 梨花梦
## 题目大意
美感评估算法为每一个数左右最近的比这个数大的值的最小值之和。

::::info[用 c++ 写]
```cpp
int k=0;
for(int i=1;i<=n;i++){
	int l=0;
	for(int j=i-1;j>=1;j--){
		if(a[j]>a[i]){
			l=a[j];
			break;
		}
	}
	int r=0;
	for(int j=i+1;j<=n;j++){
		if(a[j]>a[i]){
			r=a[j];
			break;
		}
	}
	k+=min(l,r);
}
```
::::
先给你 $n$ 和 $k$。让你构造序列 $a$。
## 思路
我觉得这么做是最自然，最公式化的。

用链表。从 $n$ 到 $1$ 插入 $i$。
则每一个 $i$ 的贡献 $b_i=min(l_i,r_i)$，其中 $l_i$ 为 $i$ 的前驱，$r_i$ 为 $i$ 的后继。且不会影响前面的贡献。

那我们就考虑 $b_i$ 所满足的条件，再构造满足 $k=\sum_{i=1}^nb_i$ 的 $b$ 序列。

### $b_i$ 的（充分必要）条件
先给结论:
1. $b_i=0$ 或 $b_i>i$
2. 每一个值最多出现两次（除 $0$ 以外）。
3. 最大值只出现一次。
4. $b_{n-1}=b_n=0$。

理由：

##### 必要性：

1. 因为左右边均要有大于自己的否则就为 $0$，所以很显然。

2. 不妨设 $b_x=b_y=b_z=q$，$x,y,z<q$。由鸽巢原理，必然 $q$ 有一边有两个 $\{x,y,z\}$，不妨设 $q$ 左边有 $x,y$。则 $b_x\le y<q$。

3. 若最大值出现两次，则两侧一定有更大值，那他自身的贡献就更大。

4. 就不说了。

##### 充分性：
最开始序列为 $n-1,n$。

若 $b_i=0$，直接插在最左侧，贡献一定为 $0$。
若 $b_i>i$，则插在 $b_i$ 的左侧或右侧，因为最多只有两个值，所以没有问题。

这也说明为什么最大值只有一个。

这里直接给已知 $b_i$ 构造原序列的代码。
::::info[Code]
```cpp

l[n-1]=0;
l[n]=n-1;
l[n+1]=n;
r[0]=n-1;
r[n-1]=n;
r[n]=n+1;
r[n+1]=n+1;
for(int i=n-2;i>=1;i--){
	if(b[i]==0){//插0右边
		l[i]=0;
		r[i]=r[0];
		l[r[i]]=i;
		r[l[i]]=i;
	}else{
		if(l[b[i]]>b[i]){//插b[i]左边
			r[i]=b[i];
			l[i]=l[b[i]];
			l[r[i]]=i;
			r[l[i]]=i;
		}else{//插b[i]右边
			l[i]=b[i];
			r[i]=r[b[i]];
			l[r[i]]=i;
			r[l[i]]=i;
		}
	}
}
```

::::
### 如何构造
~~实在太复杂了。~~
由于 $i$ 越大 $b_i$ 的条件更严苛，所以要从 $n-2$ 到 $1$。贪心的话就是较大值给大的 $i$。

我们先看看 $k$ 取到最大值 $k_{max}$。
此时一定是 $b_i=n-(n-i+1)/2$。例如 $n=8$，$b=\{4,5,5,6,6,7,0,0\}$。直观感受一下。

得到结论 $b_i\le n-(n-i+1)/2$。然后再往小算。

先赋值 $b_i=n-(n-i+1)/2$。

为保证第三条，用 `tmp` 记录是否为最大值，如果这是第二个最大值，$b_i\gets b_i-1$。

+ $k\le i$ 则没办法只能 $b_i\gets 0$。
+ $i<k\le b_i$ 直接将 $b_i\gets k$ 并且退出。
+ $b_i+1=k$，如果按下面的方法会使 $k=1$，所以分两类：

  - $i<b_i-1$，$b_i\gets b_i-1$ 之后 $k=2$ 直到 $i=1$ 时消掉。
  - $i\ge b_i-1$，没办法 $b_i\gets 0$。
+ $b_i+1<k$，$b_i$ 不变，$k\gets k-b_i$。

最后判断 $k\ne 0$ 输出 `-1`，否则按前面的方法构造 $a$ 序列。

为什么这样一定能保证第二条？因为已经保证 $b_i$ 能接近最大值就接近最大值。

::::success[AC CODE]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
#define N 2000005
int a[N],b[N],l[N],r[N];
int main(){
	int T,C;
	cin>>T>>C;
	while(T--){
		int n;
		long long k;
		scanf("%d%lld",&n,&k);
		int tmp=0;
		for(int i=n-2;i>=1;i--){
			b[i]=n-(n-i+1)/2;
			if(tmp==1&&b[i]==b[i+1])b[i]--;
			if(k<=i){
				b[i]=0;
			}else if(k<=b[i]){
				b[i]=k;
			}else if(k==b[i]+1){
				if(i<b[i]-1)b[i]--;
				else b[i]=0;
			}
			k-=b[i];
			if(b[i]>0)tmp++;
			if(k==0){
				for(int j=1;j<i;j++)b[j]=0;
				break;
			}
		}
		if(k){
			printf("-1\n");
			continue;
		}
		l[0]=0;
		l[n-1]=0;
		l[n]=n-1;
		l[n+1]=n;
		r[0]=n-1;
		r[n-1]=n;
		r[n]=n+1;
		r[n+1]=n+1;
		for(int i=n-2;i>=1;i--){
			if(b[i]==0){
				l[i]=0;
				r[i]=r[0];
				l[r[i]]=i;
				r[l[i]]=i;
			}else{
				if(l[b[i]]>b[i]){
					r[i]=b[i];
					l[i]=l[b[i]];
					l[r[i]]=i;
					r[l[i]]=i;
				}else{
					l[i]=b[i];
					r[i]=r[b[i]];
					l[r[i]]=i;
					r[l[i]]=i;
				}
			}
		}
		int x=0;
		while(r[x]!=n+1){
			x=r[x];
			printf("%d ",x);
		}
		printf("\n");
	} 
	return 0;
}
```

::::
