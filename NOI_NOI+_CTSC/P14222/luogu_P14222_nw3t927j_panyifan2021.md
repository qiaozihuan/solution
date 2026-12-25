## 题目大意

两个初始点任意的机器人，给出第 $t_i$ 秒其中一个机器人要停在 $c_i$ 的限制，可能有多个 $t_i$ 相同，每秒可移动 $v$，问最小可以满足限制的 $v$。

## 题解

无解很好判，某一个时间点需要到达超过三个位置就无解，否则一定有解。

明显速度具有单调性，于是考虑二分答案。

由于只有两个机器人，所以可以直接维护它们当前可以到达的区间，然后就可以开始分讨了。

1. 一个时间点有两个位置需要到达：

那只能是两个机器人分别到达一个位置，满足就把到达的范围改成当前点，否则改速度不可行。

2. 只有一个位置需要到达：

又要分讨三种情况。

只有第一个机器人能到达：把第一个机器人的到达范围改了。

只有第二个机器人能到达：把第二个机器人的到达范围改了。

都可以到达：这也是大部分没过的人没想到的，相当于有一个分支，留下第一个或留下第二个，实际上可以转换思路，有一个机器人留下来了，它的到达范围被改了，另一个机器人可以是自己的到达范围，也可以是前一个的到达范围，实际上它的到达范围是两者的并。

于是这题就写完了，注意判断一下边界条件。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define pb push_back
using namespace std;
struct o{
	int t,x;
}k[1000005];
int n;
bool check(int x){
	int ti=0;
	int xl=1,xr=1000000000;
	int yl=1,yr=1000000000;
	for(int i=1;i<=n;i++){
		xl=xl-(k[i].t-ti)*x;
		xr=xr+(k[i].t-ti)*x;
		yl=yl-(k[i].t-ti)*x;
		yr=yr+(k[i].t-ti)*x;
		if(k[i].t!=k[i+1].t){
			if((xl<=k[i].x&&k[i].x<=xr)||(yl<=k[i].x&&k[i].x<=yr));
			else return 0;
			if((xl<=k[i].x&&k[i].x<=xr)&&(yl>k[i].x||k[i].x>yr)){
				xl=xr=k[i].x;
			}
			else if((xl>k[i].x||k[i].x>xr)&&(yl<=k[i].x&&k[i].x<=yr)){
				yl=yr=k[i].x;
			}
			else{
				yl=min(yl,xl);
				yr=max(yr,xr);
				xl=xr=k[i].x;
			}
		}
		else{
			if((xl<=k[i].x&&k[i].x<=xr&&yl<=k[i+1].x&&k[i+1].x<=yr)){
				xl=xr=k[i].x;
				yl=yr=k[i+1].x;
			}
			else if(xl<=k[i+1].x&&k[i+1].x<=xr&&yl<=k[i].x&&k[i].x<=yr){
				xl=xr=k[i+1].x;
				yl=yr=k[i].x;
			}
			else return 0;
			i++;
		}
		ti=k[i].t;
	}
	return 1;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n;
		k[n+1].t=-1;
		for(int i=1;i<=n;i++){
			cin>>k[i].t>>k[i].x;
		}
		int pd=0;
		for(int i=1;i<=n;i++){
			if(i+2<=n&&k[i].t==k[i+1].t&&k[i].t==k[i+2].t){
				pd=1;
				cout<<"-1\n";
				break;
			}
		}
		if(pd)continue;
		int l=0,r=1000000000;
		while(l<=r){
			int mid=(l+r)/2;
			if(check(mid)){
				r=mid-1;
			}
			else l=mid+1;
		}
		cout<<r+1<<"\n";
	}
	return 0;
}
```
