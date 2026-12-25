## Description

（摘自洛谷题面，有所改编）。

给定4种天气情况出现的概率，你需要将 n 天的所有可能的 $4^n$ 种情况已某种方式编码为 01 串，使得任何一个编码不是另一个编码的前缀，求所有编码最短的期望长度。

## Solution

看到编码长度的期望最短，想到霍夫曼树求解。

容易想到暴力做法，也就是直接枚举出 $4^n$ 种不同的天气情况和概率，然后直接使用优先队列模拟霍夫曼树的构建，计算答案。

时间复杂度为 $O(n4^n)$，可以通过 $n\le 11$ 的数据，但是显然在面对 $n=20$ 规模的数据的时候会直接超时，所以我们需要优化。

哎，我们看看第一个样例，输出所有可能的概率，发现一个挺有意思的事情：有很多天气情况出现的概率是一样的。

这是不是巧合呢？其实不是，根据条件概率的相关知识，我们可以知道 $P=\prod_{i=1}^n p_i$，其中 $P$ 表示这 $n$ 天都出现我们指定的天气的概率，$p_i$ 表示第 $i$ 天出现我们指定的天气的概率。由于 $p_i$ 只有四种取值，所以也可以写出另外一种 $P$ 的计算公式 $P=p_1^xp_2^yp_3^zp_4^{n-x-y-z}$，其中 $x$ 为指定为晴朗天气的天数，$y$ 为指定为多云天气的天数，$z$ 为指定为大雨天气的天数。

我们发现只要 $x,y,z$ 确定，最后计算出的 $P$ 就是确定的，而与这 $n$ 天中具体每一天的天气是什么无关，所以对于一组 $(x,y,z)$，会有 $C_{n}^xC_{n-x}^yC_{n-x-y}^z$ 种可能的天气排列情况。

既然有这么多相同的概率，那是不是可以运用这个性质去优化构建霍夫曼树的构建呢？当然是可以的，我们考虑霍夫曼树的构建过程，从优先队列中取出当前的最小值和次小值，合并之后放回优先队列中。但是因为有很多相同的概率，所以我们可以发现有很多次操作取出的最小值和次小值都是相等的，我们可以直接加速这个过程。

我们将优先队列中的节点变为一个结构体，记录概率和对应的数量，然后先取出一个堆顶的元素，假设对应的概率为 $val$，对应的数量为 $cnt$，然后分类讨论。

1. $cnt$ 等于 $1$。

   显然这一个节点并不能完成合并，所以我们再取出第二个堆顶的元素，同样设对应的概率为 $val_0$，对应的数量为 $cnt_0$，然后从中分出一个来和这个节点合并，答案加上 $val+val_0$，然后向堆中放入一个值为 $val+val_0$，数量为 $1$ 的节点，同时，如果 $cnt_0$ 大于 $1$ 的话，向堆中放入一个值为 $val_0$，数量为 $cnt_0-1$ 的节点，也就是将剩下的值都放回去。

2. $cnt$ 为偶数。

   不用再取出第二个堆顶的元素，我们合并 $\frac{cnt}2$ 对 $val$，答案加上 $val\times cnt$，然后向堆中放入一个值为 $2\times val$，数量为 $\frac{cnt}{2}$ 的节点。

3. $cnt$ 为奇数。

   前面已经判断过 $cnt$ 等于 $1$ 的情况，所以这里 $cnt$ 大于等于 $3$。我们从这 $cnt$ 个相同元素中拆出一个单独的元素放回优先队列中，然后将剩下 $cnt-1$ 个元素按照偶数的方式处理即可。

那么这道题就写的差不多了，初始化枚举所有可能的 $(x,y,z)$ 计算概率和对应的数量放进优先队列中即可。

## Code

```c++
/*by qwer6*/
/*略去缺省源和快读快写*/
int n;
double p1,p2,p3,p4,ans;
int fac[25];
double pw1[25],pw2[25],pw3[25],pw4[25];
struct Node{
	double val;
	int cnt;
	bool operator >(const Node &a)const{
		return val>a.val;
	}
};
priority_queue<Node,vector<Node>,greater<Node>>q;
int A(int x,int y){
	return fac[y]/fac[y-x];
}
int C(int x,int y){
	return A(x,y)/fac[x]; 
}
signed main(){
	read(n);
	scanf("%lf%lf%lf%lf",&p1,&p2,&p3,&p4);
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i;
	pw1[0]=pw2[0]=pw3[0]=pw4[0]=1.0;
	for(int i=1;i<=n;i++){
		pw1[i]=pw1[i-1]*p1;
		pw2[i]=pw2[i-1]*p2;
		pw3[i]=pw3[i-1]*p3;
		pw4[i]=pw4[i-1]*p4;
	}
	for(int i=0;i<=n;i++){
		for(int j=0;j+i<=n;j++){
			for(int k=0;k+j+i<=n;k++){
				double p=pw1[i]*pw2[j]*pw3[k]*pw4[n-k-j-i];
				int cnt=C(i,n)*C(j,n-i)*C(k,n-i-j);
				q.push({p,cnt});
			}
		}
	}
	while(1){
		Node tmp1=q.top();
		q.pop();
		if(tmp1.cnt==1&&q.empty())break;
		if(tmp1.cnt==1){
			Node tmp2=q.top();
			q.pop();
			ans+=tmp1.val+tmp2.val;
			q.push({tmp1.val+tmp2.val,1});
			if(tmp2.cnt>1)q.push({tmp2.val,tmp2.cnt-1}); 
		}else if(tmp1.cnt&1){
			ans+=(tmp1.cnt-1)*tmp1.val;
			q.push({2*tmp1.val,tmp1.cnt/2});
			q.push({tmp1.val,1});
		}else{
			ans+=tmp1.cnt*tmp1.val;
			q.push({2*tmp1.val,tmp1.cnt/2});
		}
	}
	printf("%lf",ans);
}
```
