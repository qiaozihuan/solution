## 思路
### 前缀和部分
首先，我们发现 $n$ 只能放在我们构造的序列的第一项。这是因为假如 $n$ 前面有一个数 $x$，设第一项加到第 $x$ 项的和为 $y$，那很明显 $ y \equiv y+n \pmod{n}$，这个时候就重复了。有了这条性质，再加上从一加到 $n$，当 $n$ 为大于 $2$ 的奇数时，和为 $n$ 的倍数这条性质，可以得到当 $n$ 为奇数时，必有两个前缀和是 $n$ 的倍数。所以当 $n$ 为大于 $2$ 的偶数时，无法构造。\
这时考虑如何构造可行情况。\
偶数的一种可行构造为 $n,1,-2,3,-4,\cdots,n-1$ 把 $< 0$ 的数 $+n$ 即可。
### 本部分代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
	int x,t;
	cin>>x>>t;
	while(t--){
		int n;
		cin>>n;
		if(x==1){
			if(n==1){
				cout<<2<<' '<<1;
			}else if(n%2){
				cout<<0;
			}else{
				cout<<2<<' '<<n<<' ';
				for(int i=1;i<n;i++){
					if(i%2){
						cout<<i<<' ';
					}else{
						cout<<n-i<<' ';
					}
				}
			}
			cout<<endl;
		}
	}
	return 0;
}
```
### 前缀积部分
首先大于 $4$ 的合数是一定无解的，因为一定存在一组 $p$，$q$ 积是 $n$。这会和 $n$ 重复。那其他情况如何构造呢？
前面启示我们尽可能构造 $1,2,3,4,5,\cdots,n$ 这样的序列。那我们很容易得到这样的一个序列 $1,\dfrac{2}{1},\dfrac{3}{2},\dfrac{4}{3},…\dfrac{n}{n-1}$。
使得其前缀积是 $1,2,3,4,5,\cdots,n$。那如何转为整数呢？自然是逆元。由于模数 $n$ 为质数，可以直接用费马小定理求逆元。
## 完整代码
```cpp
#include<bits/stdc++.h>
using namespace std;
long long inv[100005];
int check(int x){
	for(int i=2;i*i<=x;i++){
		if(x%i==0){
			return 1;
		}
	}
	return 0;
}
int main(){
	int x,t;
	cin>>x>>t;
	while(t--){
		int n;
		cin>>n;
		if(x==1){
			if(n==1){
				cout<<2<<' '<<1;
			}else if(n%2){
				cout<<0;
			}else{
				cout<<2<<' '<<n<<' ';
				for(int i=1;i<n;i++){
					if(i%2){
						cout<<i<<' ';
					}else{
						cout<<n-i<<' ';
					}
				}
			}
			cout<<endl;
		}else{
			if(n==1){
				cout<<2<<' '<<1<<endl;
				continue;
			}
		    if(n==4){
		    	cout<<2<<' '<<"1 3 2 4\n";
		    	continue;
			}
			if(check(n)){
				cout<<0<<endl;
				continue;
			}
			inv[0]=inv[1]=1;
	        for(int i=2;i<=n;i++){
		        inv[i]=((n-n/i)*inv[n%i])%n;
	        }
	        cout<<2<<' '<<1<<' ';
	        for(int i=1;i<n-1;i++){
	        	cout<<(i+1)*inv[i]%n<<' ';
			}
			cout<<n<<endl; 
		}
	}
	return 0;
}
```
