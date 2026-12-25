## 思路

首先如果连续的点的高度一样的话，只有将所有点一起增高，才能使 $c \times \left | h_i-h_{i-1} \right | $ 变小。同理对于每个区间（在本文中区间的定义为一段电线杆高度相同的部分），只有它左右两边的点的高度都大于这个区间的高度时，增加电线杆的高度才有可能变得更优。  

接下来我们考虑如何判断每个区间应该增加多少高度。我们可以维护一个值 $k$，表示当前区间所有点都增加一个高度后所需要的钱的数量。然后我们就可以推算出第 $i$ 次增加高度需要的钱数：$k \times i+ 2 \times \left( i - 1 \right) \times 当前区间的长度$。接着我们只要求出当前区间每增加一个高度可以使 $c \times \left | h_i-h_{i-1} \right | $ 减少多少的值 $p$（当区间右端点在最右边时或者区间左端点在最左边时 $p$ 为 $c$，否则 $p$ 为 $2 \times c$），最多可以增加的高度 $q$ 就是 $\left(p-k\right)/\left( 2 \times 当前区间长度\right)+1$（但是这里要两点：1.不能超过左右两个区间的高度，否则 $p$ 会变。2.如果 $p < k$ 则无法增加高度，直接跳过当前区间即可）。那么增加 $q$ 点高度所需要的钱数就是 $k \times q + q \times \left(q - 1\right) \times 当前区间长度$。

知道这些后我们可以从左到右依次处理们一个区间。对于每个区间：  
1.看一下这个区间是否与栈顶区间高度一样，如果一样那么就将两个区间合并。  
2.将这个区间升至最高的高度。  
3.我们再看一下这个区间是否和栈顶区间高度一样，如果两个区间高度一样那么也将两个区间合并，并且返回第二步，如果不一样则将这个区间推入栈顶并处理下一个区间。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
struct draw{
	long long l,r,z,k,lh,rh;
	//分别代表当前区间的左端点，当前区间的右端点，当前区间的高度，当前区间所有点都增加一个高度后所需呀的钱的数量，左边区间的高度，右边区间的高度。 
}a[5000010];
long long n,c,q,p,num,sum,h[5000010];
stack<draw> st;
int main(  ){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>c;
	for(int i=1;i<=n;i++){
		cin>>h[i];
	}
	h[0]=1e17,h[n+1]=1e17;
	for(int i=1;i<=n;i++){
		if(h[i]==h[i-1]){
			a[num].r=i;
			a[num].k++;
			a[num].rh=h[i+1];
		}
		else{
			num++;
			a[num].l=i;
			a[num].r=i;
			a[num].z=h[i];
			a[num].k=1;
			a[num].lh=h[i-1];
			a[num].rh=h[i+1];
		}
	}
	if(num==1){
		cout<<0;
		return 0;
	}
	for(int i=1;i<=num;i++){
		while(1){
			if(st.empty( )==0&&st.top( ).z==a[i].z){
				a[i].l=st.top( ).l;
				a[i].k+=st.top( ).k;
				a[i].lh=st.top( ).lh;
				st.pop( );
			}
			if(min(a[i].lh,a[i].rh)<a[i].z){
				break;
			}
			if(a[i].l==1) p=c;
			else if(a[i].r==n) p=c;
			else if(a[i].rh<a[i].lh) p=c*2;
			else p=(c<<1);
			if(a[i].k>p){
				break;
			}
			q=(p-a[i].k)/((a[i].r-a[i].l+1)*2)+1;
			q=min(q,min(a[i].lh,a[i].rh)-a[i].z);
			sum+=a[i].k*q+q*(q-1)*(a[i].r-a[i].l+1);
			a[i].k+=2*q*(a[i].r-a[i].l+1);
			a[i].z+=q;
			if(st.empty( )==0&&st.top( ).z==a[i].z){
				a[i].l=st.top( ).l;
				a[i].k+=st.top( ).k;
				a[i].lh=st.top( ).lh;
				st.pop( );
			}
			else{
				break;
			}
		}
		st.push(a[i]);
	}
	p=st.top( ).z;
	st.pop( );
	while(st.empty( )==0){
		q=st.top( ).z;
		st.pop( );
		sum+=abs(p-q)*c;
		p=q;
	}
	cout<<sum;
	return 0;
}
```
