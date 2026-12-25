# $\textup{Description}$
给定一个长度为 $n$ 的环形数字串，要求切成 $k$ 段，使得最大值最小。

# $\textup{Solution}$
1. 由于需要最大值最小，所以分割成串的长度要尽量均匀，每个串长度为 $\lceil \frac{n}{k} \rceil$ 或 $\lceil \frac{n}{k} \rceil -1$，最大值长度一定为 $\lceil \frac{n}{k} \rceil$ 。
2. 看到最大值最小就先考虑二分答案，且答案具备可二分性。所以我们就进行二分答案最大值，优先断成长度 $\lceil \frac{n}{k} \rceil$ 的，超过最大值再断成长度 $\lceil \frac{n}{k} \rceil -1$ 的，找到段数小于等于 $k$ 的最大值。
3. 思考怎么能较快判断是断成 $\lceil \frac{n}{k} \rceil$ 还是 $\lceil \frac{n}{k} \rceil -1$，我们想到可以根据字典序比较，进而想到后缀数组。维护后缀数组之后，那我们二分就可以根据排名二分，二分排名等价于二分值，而且更加易于操作。因此比较二分的排名和当前后缀的排名之后切割。
4. 最后想想断环成链的断点有哪些，由于每 $\lceil \frac{n}{k} \rceil$ 个字符当中一定要断一下，所以我们只需要考虑前 $\lceil \frac{n}{k} \rceil$ 个作为断点。
5. 复杂度分析：

    后缀数组：$O(n \log n)$  
   二分答案：$O(n \log n)$  
   空间复杂度：$O(n)$

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5;
int x[N],y[N],t[N],rk[N],sa[N];
string s;
int n,all,m;
int A;
bool mat(int a,int b,int k){
	if(y[a]!=y[b])return false;
	if((a+k<n)^(b+k<n))return false;
	if((a+k<n)&&(b+k<n))return y[a+k]==y[b+k];
	return true;
}
void SA(){//基数排序，倍增求后缀数组
	for(int i=0;i<n;i++)t[x[i]=s[i]]++;
	for(int i=1;i<=m;i++)t[i]+=t[i-1];
	for(int i=n-1;i>=0;i--)sa[--t[x[i]]]=i;
	for(int k=1;k<=n;k<<=1){
		int num=0;
		for(int i=n-k;i<n;i++)y[num++]=i;
		for(int i=0;i<n;i++)if(sa[i]>=k)y[num++]=sa[i]-k;
		for(int i=0;i<=m;i++)t[i]=0;
		for(int i=0;i<n;i++)t[x[y[i]]]++;
		for(int i=1;i<=m;i++)t[i]+=t[i-1];
		for(int i=n-1;i>=0;i--)sa[--t[x[y[i]]]]=y[i];
		swap(x,y);
		x[sa[0]]=num=0;
		for(int i=1;i<n;i++)x[sa[i]]=mat(sa[i],sa[i-1],k)?num:++num;
		if(num>=n-1) break;
		m=num;
	}
	for(int i=0;i<n;i++)rk[sa[i]]=i;
}
bool check(int p){
	for(int i=0;i<A;i++){
		int tmp=i;
		for(int j=0;j<all;j++){
			tmp+=A-(rk[tmp]>p);//当前排名大于二分排名-1，小于就不减
			if(tmp-i>=n)return true;
		}
	}
	return false;
}
int main(){
	cin>>n>>all>>s;
	A=n/all+(n%all!=0);
	s+=s; 
	n<<=1,m='9';
	SA();
	n>>=1; 
	int l=0,r=(n<<1)-1;
	while(l<r){//二分排名
		int mid=(l+r)>>1;
		if(check(mid))r=mid;
		else l=mid+1;
	}
	for(int i=0;i<(n<<1);i++){
		if(rk[i]==r){
			for(int j=0;j<A;j++){
				cout<<s[i+j];
			}
			return 0;
		}
	}
	return 0;
}
```
