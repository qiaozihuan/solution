## 一.题目概述

[P14320 「ALFR Round 11」C2 开关灯 (switch) (hd ver.)](https://www.luogu.com.cn/problem/P14320)

这是一个**交互题**。现在有 $n(n\le500)$ 个小灯泡，有两个是坏的。你可以进行两种操作，第一种操作是将任意一个区间内的小灯泡开关状态取反，第二种操作是查询任意区间内有多少小灯泡是亮的。其中，坏了的小灯泡**一定不会**连续两次正常进行操作一。你需要在 $21$ 次操作之内找出坏了的两个小灯泡。

## 二.做题思路

大分讨题。

我们可以利用坏了的小灯泡一定不会连续两次正常进行操作一的性质，直接先对所有小灯泡进行操作一、操作二，然后分情况讨论。

### 1.有 $n$ 个小灯泡亮：

这种情况下，两个坏了的小灯泡都正常进行了操作一，那么下一次它们一定不会正常进行操作一。也就是说，再对这两个小灯泡进行操作后，它们一定是亮着的。所以直接重新对所有小灯泡进行操作一，现在一定只有两个坏了的小灯泡处于亮着的状态。接下来分别二分查找两个亮着的小灯泡位置即可。

```cpp
//两个小灯泡都亮着的情况 
inline void solve2(){
    //固定左端点为 1 并找到位置更靠右的小灯泡，因为两个小灯泡都是亮着的，所以若 mid 在靠右的小灯泡的右边，那么评测机一定会返回 2，否则一定会返回 1 或 0。
	ll l=1,r=n;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		if(op>=2) r=mid-1;
		else l=mid+1;
	}
	ans2=l;

//固定右端点为位置靠右的小灯泡并找到位置更靠左的小灯泡，因为两个小灯泡都是亮着的，所以若 mid 在靠左的小灯泡的左边，那么评测机一定会返回 1，否则一定会返回 0。
	l=1,r=ans2-1;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 "<<mid<<" "<<r<<endl;
		cin>>op;
		if(op>=1) l=mid+1;
		else r=mid-1;
	}
	ans1=r;
	return;
}
```

### 2.有 $n-2$ 个小灯泡亮：

这种情况更简单，一定是坏了的两个小灯泡没亮，分别二分查找两个暗着的小灯泡位置即可。

```cpp
//两个小灯泡都暗着的情况 
inline void solve1(){
    //固定左端点为 1 并找到位置更靠右的小灯泡，因为两个小灯泡都是暗着的，所以若 mid 在靠右的小灯泡的右边，那么评测机一定会返回 mid-2，否则一定会返回 mid-1 或 mid。
	ll l=1,r=n;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		if(op<=mid-2) r=mid-1;
		else l=mid+1;
	}
	ans2=l;
    //固定右端点为靠右的小灯泡并找到位置更靠左的小灯泡，因为两个小灯泡都是暗着的，所以若 mid 在靠左的小灯泡的左边，那么评测机一定会返回 r-mid，否则一定会返回 r-mid+1。
	l=1,r=ans2-1;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 "<<mid<<" "<<r<<endl;
		cin>>op;
		if(op<=r-mid) l=mid+1;
		else r=mid-1;
	}
	ans1=r;
	return;
}
```
### 3.有 $n-1$ 个小灯泡亮：

这种情况最复杂。我们必须先用二分查找找到这个唯一暗着的小灯泡，它就是坏了的两个小灯泡中的一个。

```cpp
    ll l=1,r=n;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		if(op<=mid-1) r=mid-1;
		else l=mid+1;
	}
	ans1=l;
```

可以先从部分分入手。找到其中一个坏了的小灯泡后，相当于把整个序列划分成了两个部分。因为另一个坏了的小灯泡上次正常进行了操作一，所以它下次一定不会正常进行操作一。若重新对所有小灯泡进行操作一，则另一个坏了的小灯泡一定是亮着的。但是刚刚找到的那个小灯泡就不一定了。容易想到，若刚刚找到的小灯泡下标为 $x$，则可以进行一次 `1 x x` 的询问，直接问出这个小灯泡是暗着的还是亮着的，在二分时减去它的影响即可。

```cpp
//考虑直接对 1~n 进行操作，则若只有一个亮着，那么它就是第二个答案，若有两个亮着，那么避开刚才找到的答案。 
	cout<<"1 1 "<<n<<endl;
	cout<<"2 "<<ans1<<" "<<ans1<<endl;
	bool k;
	cin>>k;
	l=1,r=n;
	while(l<=r){
		ll mid=(l+r)>>1;
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
        //如果 mid>=ans1，那么刚刚找到的小灯泡一定被包含在了当前区间内。若这个小灯泡是亮着的，则需要将输入的数减去 1。
		if(ans1<=mid&&k) op--;
		if(op>=1) r=mid-1;
		else l=mid+1;
	}
	ans2=l;
```

这样一共是 $22$ 次操作，只比正确答案多了 $1$ 次，考虑如何优化这一次操作。

在刚才的二分策略中，我们固定左端点为 $1$，右端点为 $mid$ 进行查询，因为这个区间很有可能包含我们刚刚找到的小灯泡，所以我们使用了形如 `1 x x` 的操作来检测这个小灯泡是不是亮着的。但是如果我们可以找到一种策略使得所有询问的区间都避开刚刚找到的小灯泡就可以省去这次单点查询。

我们发现，若询问的区间不包含刚刚找到的小灯泡,那么询问的答案不是 $0$ 就是 $1$。假设我们的询问是 $l\sim mid$ 且答案是 $0$，则 $mid+1\sim r$ 的答案一定是 $1$。也就是说，我们完全可以通过 $mid+1\sim r$ 的查询来倒推 $l\sim mid$ 的查询结果。所以二分时直接判断，若当前 $mid<x$，则查询 $l\sim mid$，反之则查询 $mid+1\sim r$。这样省去了单点查询，正好是 $21$ 次，可以通过此题。

```cpp
    cout<<"1 1 "<<n<<endl;
	l=1,r=n;
	while(l<r){
		ll mid=(l+r)>>1;
		if(mid<ans1){
			cout<<"2 "<<l<<" "<<mid<<endl;
			cin>>op;
			if(op==1) r=mid;
			else l=mid+1;
		} 
		else{
			cout<<"2 "<<mid+1<<" "<<r<<endl;
			cin>>op;
			if(op==1) l=mid+1;
			else r=mid;
		}
	}
	ans2=l;
```

## 三.完整代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

ll t,n,ans1,ans2,op;

//两个小灯泡都暗着的情况 
inline void solve1(){
	
	ll l=1,r=n;
	while(l<=r){
		
		ll mid=(l+r)>>1;
		
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		
		if(op<=mid-2) r=mid-1;
		else l=mid+1;
	}
	ans2=l;
	
	l=1,r=ans2-1;
	while(l<=r){
		
		ll mid=(l+r)>>1;
		
		cout<<"2 "<<mid<<" "<<r<<endl;
		cin>>op;
		
		if(op<=r-mid) l=mid+1;
		else r=mid-1;
	}
	
	ans1=r;
	return;
}

//两个小灯泡都亮着的情况 
inline void solve2(){
	
	ll l=1,r=n;
	while(l<=r){
		
		ll mid=(l+r)>>1;
		
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		
		if(op>=2) r=mid-1;
		else l=mid+1;
	}
	ans2=l;
	
	l=1,r=ans2-1;
	while(l<=r){
		
		ll mid=(l+r)>>1;
		
		cout<<"2 "<<mid<<" "<<r<<endl;
		cin>>op;
		
		if(op>=1) l=mid+1;
		else r=mid-1;
	}
	
	ans1=r;
	return;
}

//只有一个小灯泡是暗着的 
inline void solve3(){
	
	ll l=1,r=n;
	while(l<=r){
		
		ll mid=(l+r)>>1;
		
		cout<<"2 1 "<<mid<<endl;
		cin>>op;
		
		if(op<=mid-1) r=mid-1;
		else l=mid+1;
	}
	
	ans1=l; 
	
	cout<<"1 1 "<<n<<endl;
	
	l=1,r=n;
	while(l<r){
		
		ll mid=(l+r)>>1;
		
		if(mid<ans1){
			
			cout<<"2 "<<l<<" "<<mid<<endl;
			cin>>op;
			
			if(op==1) r=mid;
			else l=mid+1;
		} 
		else{
			
			cout<<"2 "<<mid+1<<" "<<r<<endl;
			cin>>op;
			
			if(op==1) l=mid+1;
			else r=mid;
		}
	}
	
	ans2=l;
	
	return;
}

int main(){
	
	cin>>t;
	while(t--){
		
		ll k=0;
		cin>>n;
		
		cout<<"1 1 "<<n<<endl;
		cout<<"2 1 "<<n<<endl;
		cin>>op;
		
		if(op==n-2) k=1;
		else if(op==n){
			
			cout<<"1 1 "<<n<<endl;
			k=2;
		}
		else k=3;
		
		ans1=ans2=0;
		if(k==1) solve1();
		if(k==2) solve2();
		if(k==3) solve3();
		
		cout<<"3 "<<ans1<<" "<<ans2<<endl;
	}
	
	return 0;
}
```

## 四.闲话
这个题数据真毒瘤吧（

赛时用了左右区间分别判断的方法但是忘记判断 $l=1$ 的情况导致输出 $0$ 判 WA，调了两个小时对拍 $10^7$ 组数据都正确，心态快炸了。。。
