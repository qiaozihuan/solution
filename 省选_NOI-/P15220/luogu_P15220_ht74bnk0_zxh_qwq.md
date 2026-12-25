### P15220 题解

#### 思路

看到 $N\le8$ 且 $M \le 10^{18}$ 就知道是矩阵优化 dp 了。

考虑每次 dp 有 $2^N$ 种状态（状压一下），我们考虑转移：

设当前列的状态为 $f$。

+ 如果 $f$ 当前位是 $1$，则对应下一列状态一定是 $0$；

+ 如果 $f$ 当前位是 $0$，则下一列有 $1\times 1,1\times 2,2 \times 1$ 几种选择。

+ $1 \times 1$：下一列状态为 $0$。

+ $2 \times 1$：这一位、下一位状态均为 $0$。（当这个格子与其下方格子均为空）

+ $1 \times 2$：下一列状态为 $1$。

处理出矩阵后，答案显然为转移矩阵的 $M$ 次方，第一行的第一个元素。

#### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
using namespace std;
const unsigned int mod=1e9;
int s;
struct Mat{
	int mat[257][257];
	Mat operator * (const Mat b) const{
		Mat temp;
		for(int i=0;i<s;i++)for(int j=0;j<s;j++)temp.mat[i][j]=0;
		for(int i=0;i<s;i++){
			for(int k=0;k<s;k++){
				if(mat[i][k]==0)continue;
				for(int j=0;j<s;j++){
					temp.mat[i][j]+=mat[i][k]*b.mat[k][j]%mod;
				}
			}
		}
		for(int i=0;i<s;i++)for(int j=0;j<s;j++)temp.mat[i][j]%=mod; 
		return temp;
	}
	Mat qpow(int b){
		Mat a,ans;
		for(int i=0;i<s;i++)for(int j=0;j<s;j++)a.mat[i][j]=mat[i][j];
		for(int i=0;i<s;i++)for(int j=0;j<s;j++)ans.mat[i][j]=(i==j);
		while(b){
			if(b&1)ans=ans*a;
			a=a*a;
			b>>=1;
		}
		return ans;
	}
	void print(){
		for(int i=0;i<s;i++){
			for(int j=0;j<s;j++){
				cout<<mat[i][j]<<" ";
			}
			cout<<endl;
		}
	}
}a;
main(){
	int n,m;
	cin>>n>>m;
	s=(1<<n);
	for(int i=0;i<s;i++){
		vector<int> b,c;
		c.pb(0);
		for(int j=0;j<n;j++){
			if(i&(1<<j))continue;
			vector<int> t;
			swap(t,b);
			for(auto u:c){
				if(j<n-1&&!(i&(1ll<<(j+1))))b.pb(u);
				t.pb(u+(1<<j));
				t.pb(u);
			}
			swap(t,c);
		}
		for(auto u:c)a.mat[i][u]++;
	}
	cout<<a.qpow(m).mat[0][0];
	return 0;
}
```
