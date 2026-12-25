看到 $N \le 200$ 的数据范围，考虑高斯消元。

设 $x_i$ 为第 $i$ 个人在哪个组，则问题条件可以变为

$$\bigoplus \limits_{(i,j) \in E} (x_i \operatorname{xor} x_j \operatorname{xor} 1) =0$$。

即与 $i$ 所属组别相同的 $j$ 有偶数个。

这样就有了 $n$ 个异或方程了，高斯消元解之即可。

时间复杂度 $O(\frac{n^3}{\omega})$。

代码：

```cpp
#include<bits/stdc++.h>

using namespace std;

const int maxn=200;

bitset<maxn+5> bit[maxn+5];
bool b[maxn+5];
int n;

int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		int l;
		cin>>l;
		for(int j=1;j<=l;j++){
			int x;
			cin>>x;
			bit[i][x]=1;
		}
		if(l&1){
			bit[i][i]=1;
			b[i]=1;
		}
	}
	for(int i=1;i<=n;i++){
		label:if(bit[i][i]==1){
			for(int j=1;j<=n;j++){
				if(j==i){
					continue;
				}
				if(bit[j][i]){
					bit[j]^=bit[i];
					b[j]^=b[i];
				}
			}
		}
		else{
			for(int j=1;j<=n;j++){
				if(bit[j][i]==0){
					continue;
				}
				for(int k=1;k<i;k++){
					if(bit[j][k]){
						goto label2;
					}
				}
				swap(bit[i],bit[j]);
				swap(b[i],b[j]);
				goto label;
				label2:;
			}
		}
	}
	vector<int> ans;
	for(int i=1;i<=n;i++){
		if(b[i]){
			ans.push_back(i);
		}
	}
	cout<<ans.size()<<"\n";
	for(auto i:ans){
		cout<<i<<" ";
	}
}
```
