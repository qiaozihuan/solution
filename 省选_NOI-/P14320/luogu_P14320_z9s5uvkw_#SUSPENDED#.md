[$\huge 题目传送门$](https://www.luogu.com.cn/problem/P14320)

## 前言
赛时只有 $95$ 分，赛后弄了两下就过了。\
距离 AK 最近的一次……

## 思路
$95$ 分的思路很好想：\
先翻转一次，再问一次亮灯的个数。\
然后分类讨论：
1. 如果坏的两盏灯都没亮，就直接二分查找灯的位置。
2. 如果坏的两盏灯都亮了，就再进行一次翻转，再二分查找。
3. 如果只有一盏坏的灯亮了，就先二分查找出没亮的灯的位置。再翻转一次，问一次亮灯的个数，分两类讨论。\
   如果只有一盏灯亮了，二分查找即可。\
   否则，在二分过程中避开已经找到的那盏灯。

$100$ 分需要在第三类情况下进行一些优化：
- 在找到第一盏灯后，只翻转，不询问亮灯的个数。
- 在二分时，询问前一盏灯不在的区间，这样亮灯数就只有两种：$1$ 盏或 $0$ 盏。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,l,r;
int ask(int l,int r,int c){
	while(l<r){
		int mid=(l+r)>>1,k;
		cout << "2 " << l << " " << mid << endl;
		cin >> k;
		if(k==(mid-l+1)*c) l=mid+1;
		else r=mid;
	}
	return l;
}
int main(){
	cin >> t;
	while(t--){
		cin >> n;
		if(n==2){
			cout << "3 1 2" << endl;
			continue;
		}
		cout << "1 1 " << n << endl;
		cout << "2 1 " << n << endl;
		int a,x,y,l=1,r=n;
		cin >> a;
		if(a==n-1){
			x=ask(l,r,1);
			cout << "1 1 " << n << endl;
			while(l<r){
				int mid=(l+r)>>1;
				if(x>mid){
					cout << "2 " << l << " " << mid << endl;
					cin >> a;
					if(a==1) r=mid;
					else l=mid+1;
				}else{
					cout << "2 " << mid+1 << " " << r << endl;
					cin >> a;
					if(a==1) l=mid+1;
					else r=mid;
				}
			}
			y=l;
		}else{
			int w=1;
			if(a==n){
				cout << "1 1 " << n << endl;
				w=0;
			}
			while(l<r){
				int mid=(l+r)>>1;
				cout << "2 " << l << " " << mid << endl;
				cin >> a;
				if(a==(mid-l+1)*w) l=mid+1;
				else if(a==(1-w*2)*2+(mid-l+1)*w) r=mid;
				else{
					x=ask(l,mid,w);
					y=ask(mid+1,r,w);
					break;
				}
			}
		}
		cout << "3 " << x << " " << y << endl;
	}
	return 0;
}
```
