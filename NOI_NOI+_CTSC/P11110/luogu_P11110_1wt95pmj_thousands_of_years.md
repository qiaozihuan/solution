缺乏对于转换成图形的题目的思考能力。
## solution
首先考虑 $b=0$ 部分分，我们可以把 $w$ 数组排个序，然后我们设当前能够构成的**答案**集合是 $[0,x]$，那么当前枚举到的 $w_i \le x+1$，那么我们能够构成的集合就变成了 $[0,x+w_i]$，否则不变。

我们将这个过程想象一下在图上，是不是相当于是两条线段取并集，但也不完全是，因为如果这两条线段没有交集的话，因为我们取得是答案集合，所以前缀没有完全覆盖，所以后面的线段不做贡献。

为什么过程中我们一直在使用**答案**集合就能够得出答案，是因为我们事先对于 $w$ 数组排了序，每一次选择的是当前最小值，如果在那一次中，你的**组成**集合分成了两个线段，后面的值越来越大，中间的空隙是不可能补上的。

考虑推广向正解，我们一开始肯定是一个直角三角形，那么经过这一次的选择，他的**组成**集合长这样。
![](https://cdn.luogu.com.cn/upload/image_hosting/byxpgwlq.png)
就是将原来的图形往上往右平移，发现**组成**集合是难以维护的，中间可能会多出来三角形没有覆盖，我们考虑**答案**集合，图形变成了这样。
![](https://cdn.luogu.com.cn/upload/image_hosting/rbg2of2g.png)
至少不是中间有空的类型了，能够更好的维护。

考虑正确性，也就是为什么中间空隙是无法补上的，因为图中的 $l_1$ 所在位置就是这个 $w_i$ 值，下次会更大，那么以后是无法影响到这个 $w_i \times w_i$ 的这个矩形的，这个空隙会永远保留。

那么我们考虑去维护这个**答案**集合。


首先考虑到这个的对称性，我们考虑只维护一边，然后先考虑维护一开始是等腰直角三角形的时候，如果新加入 $w_i$ 大于等于当前边长(也就是总和)的一半时，这个仍然是一个等腰三角形，我们对于每次加入记下来这总和即可。

当其不满足时，那么就会产生空缺了，如果我们画图分析，发现其实本质就是往其中插入一个平行四边形。

![](https://cdn.luogu.com.cn/upload/image_hosting/drqoitkb.png)

如图所示，那我们是不是需要做一个插入平行四边形的在线数据结构？其实是不必要的，我们还是注意到了我们是**从小往大**加入的，那么其实每次操作是在末端加入平行四边形，上述情况不会发生。

简单的来说，由于你是从小往大，$l_1$ 就一直在往上平移，那么每次的产生的平行四边形的高也是从大到小的，那么上述情况就不会存在。哦，如果高相同的话确实是往中间插，那这样可以直接认为加在末端没有区别。

那我们就能二分找到一段前缀图形，判断一个点是否这之间内，然后再二分一次找到满足 $b$ 限制的最大 $a$，进行比大小判断即可。

还有注意可能缩小成等腰直角三角形，找到当前 $k$ 的边长判断即可。
::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+9;
#define endl "\n"
int n,q,w[N],z,V,a[N],cnt,h[N],P[N],sum[N];
int lin[N],num,last=0;
bool cmp(int aa,int bb)
{
	return aa>bb;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>w[i];
	cin>>z;
	sort(w+1,w+1+n);
	for(int i=1;i<=n;i++)
	{
		sum[i]=sum[i-1]+w[i];
		if(!cnt)
		{
			if(w[i]<=num/2+1)
			{
				num+=w[i];
				continue;
			}
			a[++cnt]=num;
			h[cnt]=num;
			P[cnt]=i-1;
		}
		if(w[i]<=last)
		{
			num+=w[i];
			a[++cnt]=num;
			h[cnt]=h[cnt-1];
			last=num-h[cnt];
			P[cnt]=i;
		}
		else if(w[i]<=num+1)
		{
			h[++cnt]=(num-w[i]+1);/*这里为什么+1，原因是相邻格点之间没空隙*/
			num+=w[i];
			a[cnt]=num;
			last=num-h[cnt];
			P[cnt]=i;
		}
	}
	if(!cnt){
		a[++cnt]=num;
		h[cnt]=num;
		P[cnt]=n;
	}
	for(int i=1;i<=q;i++)
	{
		int k,A,b;
		cin>>k>>A>>b;
		k=k-V*z;
		A=A-V*z;
		b=b-V*z;
		if(A<b) swap(A,b);
		int pos=upper_bound(w+1,w+1+n,k)-w-1;
		int poss=upper_bound(P+1,P+1+cnt,pos)-P-1;
		if(poss==0)
		{
			if(sum[pos]>=A+b){
				cout<<"Yes"<<endl;V+=i;
			}
			else{
				cout<<"No"<<endl;
			}
			continue;
		}
		int opt=upper_bound(h+1,h+1+poss,b,cmp)-h-1;
		if(a[opt]-b>=A){
			cout<<"Yes"<<endl;V+=i;
		}
		else
			cout<<"No"<<endl;
	}
	return 0;
}
```

::::
