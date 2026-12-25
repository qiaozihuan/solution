A 的策略就是从大到小插入区间，能插就插，可以通过调整法证明。

考虑 B 的策略长什么样，B 肯定希望序列分的尽量平均。

我尝试了每次选区间中点和每次选上一个被选点和下一个被选点的中点，发现都不正确，原因是 B 的策略可能和 A 之后使用的长度有关。

上述策略的问题在于，每次只考虑局部分割平均，并没有考虑全局。

假设 A、B 绝对聪明时，A 会在 $x_i$ 处失败，那么 B 的策略一定是按 $x_i$ 尽可能均分。

选出所有 $x_i$ 的倍数作为关键点，那么对于所有 $x_j>x_i$ 的 $x_j$，B 都能选出至少一个关键点。

那么 A 在 $x_i$ 处失败当且仅当 $x_i$ 的倍数不超过 $i-1$ 个，即 $\frac{m}{x_i}\leq i-1$。 

找出这样的 $x_i$，B 的策略就是不断选择 $x_i$ 的倍数。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int x[105],vis[5005];
int isok,fl;
int B(int l,int r){
	if(isok) return l;
	for(int i=l;i<=r;i++){
		if(vis[i]){
			isok=1;
			return i;
		}
	}
	for(int i=l;i<=r;i++){
		if(i%fl==0) return i;
	}
	return l;
}
int A(int len){
	for(int i=1;i<=m-len+1;i++){
		int tl=1;
		for(int j=i;j<=i+len-1;j++){
			if(vis[j]){
				tl=0;
				break;
			}
		}
		if(tl) return i;
	}
	return -1;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>x[i];
	sort(x+1,x+1+n);
	reverse(x+1,x+1+n);
	for(int i=1;i<=n;i++){
		if(m/x[i]<=i-1){
			fl=x[i];
			break;
		}
	}
	if(!fl){
		cout<<"Alessia"<<endl;
		for(int i=1;i<=n;i++){
			cout<<x[i]<<" "<<A(x[i])<<endl;
			int t;
			cin>>t;
			vis[t]=1;
		}
	}else{
		cout<<"Bernardo"<<endl;
		for(int i=1;i<=n;i++){
			int l,len,r=0;
			cin>>len>>l;
			r=l+len-1;
			int pos=B(l,r);vis[pos]=1;
			cout<<pos<<endl;
		}
	}
	return 0;
} 
```
