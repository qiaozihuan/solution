🐕

比较有趣，考虑钦定所有元素都选 $A$ 项，那么此时就是要把 $n$ 个元素改成 $B$ 项，修改的权是 $D_i=B_i-A_i$，实际上就是要选最大的 $n$ 个 $D_i$，现在这道题目还额外添加了一个同色加权。

考虑同色加权会带来什么影响，假设对于同种颜色 $c$ 选择 $i$ 个的代价是 $\sum D_i+\min(len-i,i) \times c$，容易发现同一个 $c$ 的条件下依然是选 $D$ 尽量大的。

然后考虑新增一个 $i+1$，会有差分 $D_{i+1}+\Delta \times c$，其中的 $\Delta$ 就是对那个 $\min$ 减一下，由于会有多种颜色，所以就要同时考虑所有颜色，我们发现其实就是各个算差分之后，排个序的事，然后就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
struct node{
	int d,a,c;
}b[1000005];
int sum;
vector<int>vec;

inline bool cmp(node x,node y){
	if (x.c!=y.c) return x.c<y.c;
	return x.d>y.d;
}
signed main(){
	cin>>n;
	for (int i=1;i<=2*n;i++){
		cin>>b[i].d>>b[i].a>>b[i].c;
		b[i].d-=b[i].a;
		sum+=b[i].a;
	}
	
	sort(b+1,b+2*n+1,cmp);
	
	
	for (int l=1,r;l<=2*n;l=r+1){
		r=l;
		while (r<2*n && b[r+1].c==b[r].c){
			r++;
		}
		int len=r-l+1;
		int col=b[l].c;
		for (int i=1;i<=len;i++){
			int w=min(i,len-i)-min(i-1,len-i+1);
            vec.push_back(b[l+i-1].d+col*w);
		}
	}
	sort(vec.begin(),vec.end());
	reverse(vec.begin(),vec.end());
	for (int i=0;i<n;i++){
		sum+=vec[i];
	}
	cout<<sum;
	return 0;
}
```
