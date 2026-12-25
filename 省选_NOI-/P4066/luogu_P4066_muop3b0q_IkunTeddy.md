# 题目分析

两条线段不相交不好求，但是我们发现如果两条线段相交时交换相交后的路径那么就是合法的，如下图。

![pic](https://cdn.luogu.com.cn/upload/image_hosting/xcw64jdh.png)

所以我们就可以把相交这个条件去掉了。

线段只能往上和右走，这是个二维限制，所以我们考虑对排序 $x$ 维度排序降一维限制。

现在问题又转化为，在序列上求**两个不含有共同元素的不下降子序列的最长长度和**。

这个可以考虑贪心，我们依旧考虑用求一条 LIS 的思路。

我们依旧维护两条 LIS 的某一长度以哪个元素结尾的数组 $f_1$ 和 $f_2$。

当新加一个元素时：

1. 若能增加 $f_1$ 的长度直接增加 $f_1$ 长度即可。

2. 如果替换了 $f_1$，就考虑把被替换的元素去更新 $f_2$ 即可。

这样我们就用 $O(n\log n)$ 的复杂度完成双 LIS 的求解。

思路还是比较好想，复杂度也十分优秀，$n$ 完全可以给到 $10^6$。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2000+10;
int n;
struct node{
	int x,y;
	bool operator < (const node &it){
		if(x==it.x)return y<it.y;
		else return x<it.x;
	}
}s[maxn];
int ans1,ans2;
int f1[maxn],f2[maxn];
int main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>s[i].x>>s[i].y;
	sort(s+1,s+1+n);
	for(int i=1;i<=n;i++){
		if(s[i].y>=f1[ans1]){
			f1[++ans1]=s[i].y;
			continue ;
		}
		int x=upper_bound(f1+1,f1+1+ans1,s[i].y)-f1;
		int val=f1[x];
		f1[x]=s[i].y;
		if(val>=f2[ans2]){
			f2[++ans2]=val;
			continue ;
		}
		x=upper_bound(f2+1,f2+1+ans2,val)-f2;
		f2[x]=val;
	}
	cout<<ans1+ans2<<'\n';
	
	return 0;
}
```
