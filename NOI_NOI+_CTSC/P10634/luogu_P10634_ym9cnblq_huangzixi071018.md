# 题目大意：
给出两个数组 $a$ 和 $b$，求有多少个 $a$ 的子串离散化后和 $b$ 离散化后是一样的。

# 做法：
首先可以统计数组 $b$ 中在 $b_{i}$ 前面且比它小的数和小于等于它的数的个数。考虑匹配，在一个相似的数组中再匹配一位肯定是要大于它的和等于它的和小于它的数量要一样。这样我们就可以改改字符串的匹配操作。这个做法就需要维护比它小的数和小于等于的数，可以想到树状数组维护即可，详细见代码。

# 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5;
int up,tree[N],a[N],b[N],ca[N],cb[N],f[N];
int lowbit(int x){
	return x&(-x);
}
void add(int x,int y){
	for(int i=x;i<=up;i+=lowbit(i)){
		tree[i]+=y;
	}
}
int query(int x){
	int res=0;
	for(int i=x;i>=1;i-=lowbit(i)){
		res+=tree[i];
	}
	return res;
}
void clear(int x){
	for(int i=x;i<=up;i+=lowbit(i)){
		tree[i]=0;
	}
}
bool check(int x,int y){
	if(query(x)==ca[y]&&query(x-1)==cb[y]){
		return 1;
	}
	return 0;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int n,m;
	cin>>n>>m>>up;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=m;i++){
		cin>>b[i];
		add(b[i],1);
		ca[i]=query(b[i]);
		cb[i]=query(b[i]-1);
	}
	for(int i=0;i<=up;i++){
		tree[i]=0;
	}
	for(int i=2,j=0;i<=m;i++){
		add(b[i],1);
		while(j&&!check(b[i],j+1)){
			for(int k=i-j;k<=i-f[j]-1;k++){
				add(b[k],-1);
			}
			j=f[j];
		}
		if(check(b[i],j+1)){
			j++;
		}
		f[i]=j;
	}
	for(int i=0;i<=up;i++){
		tree[i]=0;
	}
	vector<int>ans;
	for(int i=1,j=0;i<=n;i++){
		add(a[i],1);
		while(j&&!check(a[i],j+1)){
			for(int k=i-j;k<=i-f[j]-1;k++){
				add(a[k],-1);
			}
			j=f[j];
		}
		if(check(a[i],j+1)){
			j++;
		}
		if(j==m){
			ans.push_back(i-m+1);
		}
	}
	cout<<ans.size()<<"\n";
	for(int i:ans){
		cout<<i<<"\n";
	}
	return 0;
}
```
