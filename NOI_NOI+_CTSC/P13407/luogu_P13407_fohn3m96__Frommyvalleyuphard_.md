这道题你会发现一个事情，你的打印栈里只可能是 $ABCABC...$，$BCABCA...$ 或者 $CABCAB...$，因为如果出现两个相同且相邻的字母和一个没有区别，还需要多 $2$ 步，或者有两个相同且间隔 $1$ 个字母的情况，比如，如果出现形如 $ABA$，和你先放入 $AB$，然后弹出 $B$，没有区别，即便后面有了 $B$，因为你进行 $ABA$ 需要 $6$ 步，而 $AB$ 然后弹出只需要 $4$ 步，之后出现 $B$ 只不过是再多 $2$ 步，刚好持平，所以这样就得到了栈的摆放规则。

然后的 $dp$ 状态和转移比较容易，不同人有不同的写法，一般来说就是设一维为打印到第 $i$ 个，另一维为栈的大小 $j$，然后还有 $2$ 维是栈当前状态，其他可以外加但不影响复杂度为 $O(n^2)$。因为如果开朴素数组至少得要 $7000×7000×3×3$ 大小，大约 $1682MB$，所以需要滚动数组，还需要一些卡常技巧才能通过。

我写的代码未必为最好的，但是可以作为参考。

```cpp
#include<bits/stdc++.h>
using namespace std;
int dp[2][4][5][7500],t,n,po,ans;string s;
int main(){
	cin>>t;
	for(int j=0;j<t;j++){
		cin>>s;n=s.size();ans=25000;
		for(int k=0;k<=n+1;k++){
			for(int l=0;l<4;l++){
				for(int m=0;m<5;m++){
					dp[0][l][m][k]=dp[1][l][m][k]=25000;
				}
			}
		}
		dp[0][3][4][0]=0;
		for(int k=0;k<n;k++){
			if(s[k]=='A'){
				po=0;
			}else if(s[k]=='B'){
				po=1;
			}else{
				po=2;
			}
			if(k!=0&&s[k]==s[k-1]){
				continue;
			}
			for(int m=0;m<4;m++){
				for(int r=0;r<5;r++){
					if(m==r||m==po||r==po||(m==3||r==4)&&!(m==3&&r==4)){
						continue;
					}
					for(int l=1;l<=n;l++){
						dp[1][po][m][l]=min(dp[1][po][m][l],dp[0][m][r][l-1]+1);
					}
					if(r==3){
						const int l=1;dp[1][po][r][l]=min(dp[1][po][r][l],dp[0][m][po][l+1]+1);
                        if(m!=3){
                            dp[1][po][r][l]=min(dp[1][po][r][l],dp[0][3-m-po][m][l+2]+2);
                        }
					}else{
						for(int l=2;l<=n;l++){
							dp[1][po][r][l]=min(dp[1][po][r][l],dp[0][m][po][l+1]+1);
						}
                        if(m!=3){
                            for(int l=2;l<n;l++){
						    	dp[1][po][r][l]=min(dp[1][po][r][l],dp[0][3-m-po][m][l+2]+2);
					    	}
                        }
					}
				}
			}
			for(int m=0;m<4;m++){
				for(int r=0;r<5;r++){
					if(m==r||(m==3||r==4)&&!(m==3&&r==4)){
						continue;
					}
					for(int l=0;l<=n+1;l++){
						dp[0][m][r][l]=dp[1][m][r][l];dp[1][m][r][l]=25000;
					}
				}
			}			
		}
		for(int k=0;k<=n+1;k++){
			for(int l=0;l<4;l++){
				for(int m=0;m<5;m++){
					ans=min(ans,dp[0][l][m][k]+k);
				}
			}
		}
		cout<<"Case #"<<j+1<<": "<<ans+s.size()<<'\n';
	}
}
```
