终于场紫了，不容易啊！/ll

我感觉我的做法挺人类的，不过我不清楚这算是什么算法，也许是 DP，但绝对不是 DP of DP。
:::info[广告]
安利一下我的[游记](https://www.luogu.com.cn/article/fkt8uxwi)，值得注意的是还有一首诗。

100+100+100+15=315，实在忍不了了。
:::
## 思路：
对于一组点对，我们可以抽象为如下一张图：

![微信图片_20261106125034_64_35(1).jpg](https://cdn.luogu.com.cn/upload/image_hosting/1xhsg1jb.webp)

显然我们可以对于每一个点，往前找到最远点和次远点，以及第三远点。我们可以发现，终点可以取到的必然是最远和次远可以到达而第三远不可到达的，题目要求恰好两条路径。

![微信图片_20261106125034_64_35(2).jpg](https://cdn.luogu.com.cn/upload/image_hosting/ooptq0hn.webp)

如图所示，我们就可以找到这样一个区间。

那么现在就是左右两边“独一无二的路径”如何找了。

![微信图片_20261106125034_64_35.jpg](https://cdn.luogu.com.cn/upload/image_hosting/pg678knf.webp)

显然因为是独一无二，所以首先就必然是区间左端点 $l$ 可以到达而 $l+1$ 不可以到达的，不然的话又是会变成四条路径，不可取。

所以我们可以算出左边可取的点对数，同理右边的也可以求出来。

现在再考虑部分不可取情况：

![微信图片_20261106125035_65_35.jpg](https://cdn.luogu.com.cn/upload/image_hosting/4qyc21l9.webp)

对于不可取的情况，我们只需要考虑向左向右跳时的那个最远点，也就是左：$l$，右：$i$。对于不可取的，那么向左向右的点集也就都不可取了。

最后把左右可走点的数量的乘积加起来即可。
## 代码解释：
为了避免有人不会写，特加此栏。

首先我们可以算出，像左右跳一次可以到达的最远点：

```cpp
int l=1;
for(int i=1;i<=n;i++){
	while(x[i]-x[l]>d) l++;
	w1[i]=l;
}
int r=n;
for(int i=n;i>=1;i--){
	while(x[r]-x[i]>d) r--;
	w2[i]=r;
}
```

接着就处理向左向右条可为“独一无二路径”的点集。

就像图片里说的一样，结合代码，我们可以到达的区间就是 $w1_i\sim w1_{i+1}-1$。同理可得右边的是 $w2_{i-1}+1\sim w2_i$。

```cpp
for(int i=1;i<n;i++){
	if(w1[i]!=w1[i+1]){
		pre[i]=pre[w1[i]]+((w1[i+1]-1)-w1[i]+1);
	}
}
for(int i=n;i>=2;i--){
	if(w2[i]!=w2[i-1]){
		suf[i]=suf[w2[i]]+(w2[i]-(w2[i-1]+1)+1);
	}
}
```

预处理完事了后，我们就可以计算答案了。

首先，这个点应该至少能跳到 $3$ 个点，包括他自己。

接着我们就可以表示出这三个点：$w1_i,w1_i+1,w1_i+2$。

那么区间就是：$w1_{w1_i+1}\sim w1_{w1_i+2}-1$，这个我们前面的图片里可以看出。

还剩下的就是处理边界情况：左边的必然就是要求 $w1_i$ 的最远点不超过 $L$ 即可，右边的则是要求 $i+1$ 到 $w1_i+1$ 这个点的距离超过 $d$，即无法跳到次远。

```cpp
int ans=0;
for(int i=1;i<=n;i++){
	if(w1[i]+2<=i){
		int j1=w1[i];
		int j2=w1[i]+1;
		int j3=w1[i]+2;
		int L=w1[j2];
		int R=w1[j3]-1;
		if(L<=R){
			int nump=(x[w1[j1]]>=x[L]?pre[L]:0);
			int nums=(x[i+1]-x[j2]>d?suf[i]:0);
			ans=ans+((R-L+1)+nump)*(nums+1);
		}
	}
}
cout<<ans<<"\n";
```

于是这道题我们就做完了，感觉上位青到中位蓝左右吧，不到紫题。

不确定是不是假解，欢迎 hack。
## code：
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int NA=2e6+5;
int n,d;
int x[NA],w1[NA],w2[NA],pre[NA],suf[NA];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
	int c,t;
	cin>>c>>t;
	for(int q=1;q<=t;q++){
		cin>>n>>d;
		for(int i=1;i<=n;i++){
			cin>>x[i];
			w1[i]=w2[i]=pre[i]=suf[i]=0;
		}
		int l=1;
		for(int i=1;i<=n;i++){
			while(x[i]-x[l]>d) l++;
			w1[i]=l;
		}
		int r=n;
		for(int i=n;i>=1;i--){
			while(x[r]-x[i]>d) r--;
			w2[i]=r;
		}
		for(int i=1;i<n;i++){
			if(w1[i]!=w1[i+1]){
				pre[i]=pre[w1[i]]+((w1[i+1]-1)-w1[i]+1);
			}
		}
		for(int i=n;i>=2;i--){
			if(w2[i]!=w2[i-1]){
				suf[i]=suf[w2[i]]+(w2[i]-(w2[i-1]+1)+1);
			}
		}
		int ans=0;
		for(int i=1;i<=n;i++){
			if(w1[i]+2<=i){
				int j1=w1[i];
				int j2=w1[i]+1;
				int j3=w1[i]+2;
				int L=w1[j2];
				int R=w1[j3]-1;
				if(L<=R){
					int nump=(x[w1[j1]]>=x[L]?pre[L]:0);
					int nums=(x[i+1]-x[j2]>d?suf[i]:0);
					ans=ans+((R-L+1)+nump)*(nums+1);
				}
			}
		}
		cout<<ans<<"\n";
	}
	return 0;
}
/*
开考 180 分钟完成。 

齐芒保佑我思路正确！ 
*/ 
```
