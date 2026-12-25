给出一种新的做法。虽然整体复杂度 $O(n \log n)$，但是显然跑不满。以下默认下标从 $1$ 开始。

考虑如何判断 $s$ 是双回文串。注意到如果设 $x$ 为 $|w|$，那么以下条件是 $s$ 为双回文串的充要条件：

![](https://cdn.luogu.com.cn/upload/image_hosting/c60xcpbp.png)

利用 manacher 跑出 $a_i$ 表示以 $s_i$ 和 $s_{i+1}$ 之间的位置为中心的最长回文串长度。考虑第一个 $ww^R$ 的中心位置 $l$，设 $|w|=x$，则可寻找出一个双回文串当且仅当 $a_l \ge x$ 且 $a_{l+x} \ge 2x$。前者条件容易满足（枚举 $x \le a_l$ 即可），但是后者仍具有挑战性。

注意到 $\ge 2x$ 这个下限并非定值，这并非我们想要的。考虑设 $b_i=a_i-2i$，此时 $a_{l+x} \ge 2x$ 等价于 $b_{l+x} \ge -2l$，这时下限成为定值。我们只需要找出最大的 $x$ 使得 $b_{l+x}$ 满足条件，使用 ST 表维护最值，二分即可。

代码有点丑。欢迎来 hack 来证明我是小丑。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
const int N=1000010;
string s,w;
int rr[N],a[N],b[N]; 
int st[N][23];
int get(int l,int r){
	if(l>=n || l>r) return -1e9;
	r=min(r,n-1);
	int lox=log2(r-l+1);
	return max(st[l][lox],st[r-(1<<lox)+1][lox]);
}
int main(){
	cin>>n>>s;
	w="(#";
	for(auto i:s) w+=i,w+='#';
	w+=')';
	for(int i=1,l=0,r=-1;i<(int)w.size();i++){
		int len=(i>r)?1:min(rr[l+r-i],r-i+1);
		while(w[i-len]==w[i+len]) len++;
		rr[i]=--len;
		if(i+len>r) l=i-len,r=i+len;
	}
//	cout<<w<<endl;
//	for(int i=0;i<(int)w.size();i++) cout<<rr[i]<<" ";cout<<endl;
	for(int i=1;i<n;i++) a[i]=rr[i*2+1]/2,b[i]=a[i]-2*i,st[i][0]=b[i];
	for(int j=1;(1<<j)<n;j++) for(int i=1;i<n-(1<<j)+1;i++) st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	int ans=0;
	for(int i=1;i<n;i++){
		int l=1,r=a[i];
		while(l<=r){
			int mid=(l+r)/2;
			if(get(i+mid,i+a[i])+2*i>=0) ans=max(ans,mid*4),l=mid+1;
			else r=mid-1;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
