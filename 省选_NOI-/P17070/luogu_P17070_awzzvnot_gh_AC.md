首先我们可以看到三角形的三条边分别为 $t-1$、$t$、$t+1$，根据海伦公式我们可以得到 $p= \frac{3}{2} \times t$，接着就能求得三角形面积 $S= \sqrt{p\times(p-t+1)\times(p-t)\times(p-t-1)}$ 那么问题也就转化成了满足 $\sqrt{p\times(p-t+1)\times(p-t)\times(p-t-1)}$ 这一长串东西是一个完全平方数的 $t$ 有哪些。

但这样看上去太麻烦，我们将它简化一下：

首先将 $p= \frac{3}{2} \times t$ 代入得到 $\sqrt{\frac{3}{2} t\times(\frac{3}{2} t-t+1)\times(\frac{3}{2} t-t)\times(\frac{3}{2} t-t-1)}$。 

再进行一些减法就变成了 $\sqrt{\frac{3}{2} t\times(\frac{1}{2} t+1)\times(\frac{1}{2} t)\times(\frac{1}{2} t-1)}$。

接着运用一下平方差公式和一些小学乘法就很容易得到 $\sqrt{\frac{3}{4} t^2\times(\frac{1}{4} t^2-1)}$。

将能直接平方出来的挑出来 $\frac{1}{4}t \times \sqrt{3t^2-12}$ 这样就只需要求出哪些 $t$ 能满足 $\sqrt{3t^2-12}$ 是一个完全平方数，这样子写一份暴力代码就能很快求出 $10^9$ 以内的 $t$，暴力代码就不放了，下面是这些 $t$ 的值：

1. 4
2. 14
3. 52
4. 194
5. 724
6. 2702
7. 10084
8. 37634
9. 140452
10. 524174
11. 1956244
12. 7300802
13. 27246964
14. 101687054
15. 379501252

仔细观察就可以发现 $t_i=4\times t_{i-1}-t_{i-2}$ 这样得到前两个 $t$ 的值之后就能很容易的得出之后所有的 $t$ 了，粗略算了一下大约有 $53$ 个左右。

最后我们只需预处理出所有的 $t$ 然后每一次输入完进行一个个比较找到第一个大于等于输入的 $t$ 之后输出即可。

```cpp
#include<iostream>
#include<cstring>
#include<cmath>
using namespace std;
const long long mod=1e8;
const int N=54;
long long t;
string s;
long long ans[81][10];
long long ans_len[81];
long long a[10],a_len;
int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	
	cin>>t;
	ans_len[0]=1,ans_len[1]=1;
	ans[0][1]=2,ans[1][1]=4;
	for(int i=2;i<=70;i++){
		ans_len[i]=ans_len[i-1];
		for(int j=1;j<=ans_len[i];j++)
			ans[i][j]=ans[i-1][j]*4;
		for(int j=1;j<=ans_len[i-2];j++)
			ans[i][j]-=ans[i-2][j];
		for(int j=1;j<=ans_len[i];j++){
			if(ans[i][j]<0) ans[i][j+1]--,ans[i][j]+=mod;
			else ans[i][j+1]+=ans[i][j]/mod,ans[i][j]%=mod;
			if(ans[i][ans_len[i]+1]!=0) ans_len[i]++;
		}
	}
	while(t--){
		cin>>s;
		long long c=1;
		memset(a,0,sizeof(a));
		a_len=1;
		for(int i=s.size()-1;i>=0;i--){
			a[a_len]+=(s[i]-'0')*c;
			c*=10;
			if(c>=mod) c=1,a_len++;
		}
		if(a[a_len]==0) a_len--;
		bool pd=0;
		for(int i=1;i<=N;i++){
			if(ans_len[i]<a_len) continue;
			else if(ans_len[i]>a_len) pd=1;
			else{
				for(int j=ans_len[i];j>=1;j--){
					if(ans[i][j]>a[j]){
						pd=1;
						break;
					}
					else if(ans[i][j]<a[j]) break;
					else if(j==1&&ans[i][j]==a[j]) pd=1;
				}
			}
			if(pd){
				for(int j=ans_len[i];j>=1;j--){
					long long m=ans[i][j];
					if(j!=ans_len[i]) while(m*10<mod){
						cout<<"0";
						m*=10;
					}
					cout<<ans[i][j];
				}
				cout<<"\n";
				break;
			}
		}
		if(!pd) cout<<"-1\n";
	}
	return 0;
}
```
