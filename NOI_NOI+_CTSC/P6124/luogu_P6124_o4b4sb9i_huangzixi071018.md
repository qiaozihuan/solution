# 题意：
找到第 $n$ 个数，它的十进制是二进制的后缀。

# 做法：
因为是二进制，所以肯定只用考虑 $0$ 和 $1$。大的满足条件的数一定是由小的满足条件的数前面加一位 $1$ 得到的（因为若 $1$ 加在第 $k$ 位，则十进制加 $10^k$，二进制也要加上，$10^k$ 等于 $5^k$ 乘 $2^k$，所以加的最低位是第 $k$ 位，所以不会对前 $k-1$ 位有影响）。先选择要加 $1$ 的那一位，再取出前面算出的满足条件的数，如果这个数的二进制的第 $k$ 位为 $0$，那么在第 $k$ 为加 $1$ 也满足条件（因为 $5^k$ 模 $2$ 一定为 $1$，所以第 $k$ 位加一之后，二进制上第 $k$ 位肯定也会加一，所以如果二进制上第 $k$ 位为 $1$，就会进位，则第 $k$ 位会变为 $0$，不满足条件）否则不满足条件，可以打上标记（因为如果这一位为 $0$，可二进制中为 $1$，也矛盾，不能成立）。因为加一的 $k$ 位是递增的，所以也不用考虑答案的顺序，找到之后直接输出即可。

# 实现：
取出一个之前满足条件的数，让它除以 $k$ 次 $2$，取出最后一位模 $2$ 的值就是二进制中的第 $k$ 位。再判是否为 $0$ 即可，需要使用高精度。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e4+5;
int len;
struct node{
	vector<int>a;
}d[N];
bool v[N];
void chu2(vector<int>&x){//除以2
	for(int i=x.size()-1;i>=0;i--){
		if(i>0){
			x[i-1]+=(x[i]%2)*10;
		}
		x[i]=x[i]/2;
	}
}
void out(vector<int>x){
	for(int i=x.size()-1;i>=0;i--){
		cout<<x[i];
	}
	cout<<"\n";
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n;
	cin>>n;
	len=1;
	d[0].a.push_back(0);
	d[1].a.push_back(1);
	for(int k=1;;k++){
		int up=len;
		for(int i=0;i<=up;i++){
			if(v[i])continue;
			vector<int>h;
			h=d[i].a;
			for(int j=1;j<=k;j++){//求二进制中的第k位
				chu2(h);
			}
			if(h[0]%2==0){//第k位是否符合
				h=d[i].a;
				for(int j=d[i].a.size();j<k;j++){//补0
					h.push_back(0);
				}
				h.push_back(1);
				d[++len].a=h;
				if(len>=n){
					out(d[n].a);
					return 0;
				}
			}else{
				v[i]=1;
			}
		}
	}
	return 0;
}
```
