神秘 IO 交互。

## Solution P14320

### Idea

受到询问次数 $\le 21$ 的启发，我们考虑二分求解，就像 [P14083](https://www.luogu.com.cn/problem/P14083)、[P14210](https://www.luogu.com.cn/problem/P14210) 一样。

如果你取反一次，那么会发生什么呢？

有以下三种情况：

1. 全部都被取反了。
2. 有一个没有被取反。
3. 有两个没有被取反。

先考虑情况 $3$。用二分可以求出靠左的答案。

再次二分，我们可以求出靠右的答案。

然后再考虑情况 $1$。

观察题目，得到性质：**损坏的灯泡不会连续两次取反**。

也就是我再取反一次，所有好的灯泡一定会关，坏的灯泡一定会开。

同情况 $3$，两次二分即可。

现在考虑情况 $2$。求解第一个答案（没有被取反的）是简单的。

关键是第二个答案。

首先我们要取反。此时第二个答案一定不被取反（因为它上一次被取反了）。

但是第一个答案是否被取反是未知的，我们要避免第一个答案的影响。

所以我们要在询问中，对于询问左半边还是右半边，根据 $mid$ 与 $ans_1$ 的关系做一个分类讨论。

- 如果 $ans_1$ 在 $mid$ 右边，询问左半边区间是最保险的。
- 如果 $ans_1$ 在 $mid$ 左边，询问右半边区间是最保险的。
- 如果 $ans_1=mid$，那么询问右半边（注意是 $[mid+1,r]$）最保险。

这里主要解释一下第三种情况。

我们二分的 $mid=\lfloor\dfrac{l+r}{2}\rfloor$，所以只要 $l\ne r$，$mid< r$ 是恒成立的。证明考虑令 $r=l+1$。

又因为至少有 $2$ 个答案，所以二分出的区间长度不可能小于 $2$。

所以询问 $[mid+1,r]$ 最为保险。

### Code

```cpp lines=15,26,39,52,63,72,87,98 line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N=505;
int n,ans1,ans2;
void solve(){
	cin>>n;
	cout<<"1 1 "<<n<<endl;
	cout<<"2 1 "<<n<<endl;
	ans1=0;ans2=0;
	int t;cin>>t;
	if(t==n-2){
		int l=1,r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			cout<<"2 "<<l<<' '<<mid<<endl;//询问情况 1 左区间，找到最靠左的答案
			cin>>t;
			if(t==mid-l+1)l=mid+1;
			else{
				ans1=mid;
				r=mid-1;
			}
		}
		l=ans1+1;r=n;//注意替换左右端点防止再次找到第一个答案
		while(l<=r){
			int mid=(l+r)>>1;
			cout<<"2 "<<l<<' '<<mid<<endl;//二次询问
			cin>>t;
			if(t==mid-l+1)l=mid+1;
			else {
				ans2=mid;
				r=mid-1;
			}
		}
	}
	if(t==n-1){
		int l=1,r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			cout<<"2 "<<l<<' '<<mid<<endl;
			cin>>t;
			if(t==mid-l+1)l=mid+1;
			else{
				ans1=mid;
				r=mid-1;
			}
		}
		cout<<"1 1 "<<n<<endl;
		l=1;r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			if(ans1>mid){
				cout<<"2 "<<l<<' '<<mid<<endl;//答案 1 在右边
				cin>>t;
				if(!t){
					l=mid+1;
				}
				else{
					r=mid-1;
					ans2=mid;
				}
			}
			else if(ans1<mid){
				cout<<"2 "<<mid<<' '<<r<<endl;//答案 1 在左边
				cin>>t;	
				if(!t)r=mid-1;
				else{
					l=mid+1;
					ans2=mid;
				}
			}
			else{
				cout<<"2 "<<mid+1<<' '<<r<<endl;//答案与 mid 重合
				cin>>t;
				if(!t)r=mid-1;
				else{
					l=mid+1;
					ans2=mid;
				}
			}
		}
	}
	if(t==n){
		cout<<"1 1 "<<n<<endl;
		int l=1,r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			cout<<"2 "<<l<<' '<<mid<<endl;//与情况 1 相同
			cin>>t;
			if(!t)l=mid+1;
			else{
				ans1=mid;
				r=mid-1;
			}
		}
		l=ans1+1;r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			cout<<"2 "<<l<<' '<<mid<<endl;
			cin>>t;
			if(!t)l=mid+1;
			else {
				ans2=mid;
				r=mid-1;
			}
		}
	}
	if(ans1>ans2)swap(ans1,ans2);
	cout<<"3 "<<ans1<<' '<<ans2<<endl;
}
int main(){
	int T;cin>>T;
	while(T--){
		solve();
	}
}
```
