注意到如果 $2L$ 确定，那么可以按照如下方式 $\mathcal{O}(n)$ 时间内确定答案。

定义 $dp_{i,0/1}$ 表示右端点为 $i$，使用 $h_i/2L-h_i$ 为结尾的序列的最小左端点。

- 初值均为 $i$。
- 若 $h_{i-1}<h_i$，则 $dp_{i,0}$ 可取 $dp_{i-1,0}$。
- 若 $2L-h_{i-1}<h_i$，则 $dp_{i,0}$ 可取 $dp_{i-1,1}$。
- 若 $2L-h_{i-1}<2L-h_i$（即 $h_{i-1}>h_i$），则 $dp_{i,0}$ 可取 $dp_{i-1,1}$。
- 若 $h_{i-1}<2L-h_i$，则 $dp_{i,0}$ 可取 $dp_{i-1,1}$。
- 综合每次考虑的 $2L$，记 $c_i$ 为右端点为 $i$，可能的 $dp_{i,0/1}$ 的最小值，答案为 $\sum_{i=1}^{n}(i-c_i)$。

将这个转移关系画成一张图，如图所示

![](https://cdn.luogu.com.cn/upload/image_hosting/3xt5a8il.png)

观察可得性质：
- 二元组 $(u,v)$ （$1\leq u < v \leq n$，下同）合法，当且仅当 $dp_{u,0/1}$ 和 $dp_{v,0/1}$ 有至少一条路径。
- 若二元组 $(u,v)$ 合法，则 $\forall (l,r),u\leq l< r\leq v$，二元组 $(l,r)$ 合法。

由第二条联想到可以用双指针处理问题。

由于 $dp_{i,0}$ 是否可取 $dp_{i-1,0}$，$dp_{i,1}$ 是否可取 $dp_{i-1,1}$ 与 $L$ 的取值无关，则 $h_{i-2}<h_{i-1}<h_i$ 或者 $h_{i-2}>h_{i-1}>h_i$ 时 $i-2$ 和 $i$ 必然连接。

考虑如下情况：

- $h_{i-2}\leq h_{i-1}\geq h_i$，此时不考虑 $2L$ 取值，转移关系至多如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/828h51mg.png)

此时若 $i-2$ 和 $i$（即图示中的 $1$ 和 $3$）相连，则 $dp_{i-2,0}$ 和 $dp_{i-1,1}$ 有边或者 $dp_{i-1,0}$ 和 $dp_{i,1}$ 有边，第一个条件要求 $h_{i-2}<2L-h_{i-1}$，第二个条件要求 $h_{i-1}<2L-h_{i}$，则为了满足要求，至少应 $2L>\min(h_{i-2}+h_{i-1},h_{i-1}+h_i)$。

- $h_{i-2}\geq h_{i-1}\leq h_i$，此时不考虑 $2L$ 取值，转移关系至多如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/vb9ntb54.png)

此时若 $i-2$ 和 $i$ 相连，则 $dp_{i-2,1}$ 和 $dp_{i-1,0}$ 有边或者 $dp_{i-1,1}$ 和 $dp_{i,0}$ 有边，第一个条件要求 $2L-h_{i-2}<h_{i-1}$，第二个条件要求 $2L-h_{i-1}<h_{i}$，则为了满足要求，至少应 $2L<\max(h_{i-2}+h_{i-1},h_{i-1}+h_i)$。

将以上条件综合，可发现 $2L$ 的取值一定是一个区间，使用两个 set 即可维护。

最后，可能存在部分取值使得 $i-1$ 和 $i$ 不连通的情况（比如若 $h_{i-1}=h_i$，则 $2L$ 不能取 $2h_i$），但是由于可取的区间一定是无穷集或空集，所以不对答案造成影响。

code：
```cpp
#include<bits/stdc++.h>
using namespace std;
 
const long long inf=1e18;
int n;
long long h[500005];	
multiset<long long>a={-inf},b={inf};
void ad(int po){
	if(po>=3&&po<=n){
		if(h[po-2]<=h[po-1]&&h[po-1]>=h[po]){
			a.insert(min(h[po-2]+h[po-1],h[po-1]+h[po]));
		}	
		if(h[po-2]>=h[po-1]&&h[po-1]<=h[po]){
			b.insert(max(h[po-2]+h[po-1],h[po-1]+h[po]));
		}
	}
}
void re(int po){
	if(po>=3&&po<=n){
		if(h[po-2]<=h[po-1]&&h[po-1]>=h[po]){
			a.erase(a.find(min(h[po-2]+h[po-1],h[po-1]+h[po])));
		}
		if(h[po-2]>=h[po-1]&&h[po-1]<=h[po]){
			b.erase(b.find(max(h[po-2]+h[po-1],h[po-1]+h[po])));
			
		}
	}
}
int main(){
	cin>>n; 
	for(int i=1;i<=n;i++)cin>>h[i];
	long long ans=0;
	int r=2;
	for(int l=1;l<n;l++){
		if(l==r){
			r++;
			ad(r); 
		}
		re(l+1);//即清除 l+1 和 l-1 的连接对答案造成的影响
		while(r<=n&&*a.rbegin()<*b.begin()){
			r++;
			ad(r);
		}
		re(r);
		r--;
		ans+=r-l;
	}
	cout<<ans;
	return 0;
}

```
