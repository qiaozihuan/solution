考虑 dp。

令 $f_{i,j}$ 表示当前的位置和当前段的首字母。枚举分段点 $j$，判断 $\sum^{1}_{j=i-1}s_{j+1\cdots i}$ 是否有连续字符进行转移。

考虑优化。

我们需要简化判断 $\sum^{1}_{j=i-1}s_{j+1\cdots i}$ 是否有连续字符这个部分。可以通过记录倒数第二段的首字母和当前段的末尾字母以及之前的 $f$ 数组中记录的信息得知。

那么状态定义就变成了这样：

令 $f_{i,a,b,c}$ 表示当前的位置和当前段的尾字母、首字母、上一段的首字母。

转移分两种：

```cpp
if(b==c) f[i][d][d][a]+=f[i-1][a][b][c],f[i][d][d][a]%=mod;
if(b!=d) f[i][a][d][c]+=f[i-1][a][b][c],f[i][a][d][c]%=mod;
```

再根据 $s_i$ 是否为 $?$ 进行分类。

若 $s_i$ 为 $?$，则 $d$ 为四个字母对应的任意数字。

否则 $d$ 为 $s_i$。

转移的示意图：

```
(c...)(a...b) -> (a...)(d...d) (c==b)
(c...)(a...b) -> (c...)(a...d) (b!=d)
```

注意一下初始值和统计答案时用的 dp 状态。

```cpp
#include<bits/stdc++.h>
#define int long long

#define mod 1000000007

using namespace std;
string s;
int n,f[100005][4][4][4];
int get(char c){
	if(c=='A') return 0;
	if(c=='T') return 1;
	if(c=='G') return 2;
	if(c=='C') return 3; 
}
char c[4]={'A','T','G','C'};
/*
f {i,a,b,c} ->
i=pos
a=now's last
b=now's first
c=last's first
->
(c...)(a...b)
*/
signed main(){
	cin>>s;
	n=s.length();
	s='#'+s;
	for(int a=0;a<4;a++){
		for(int b=0;b<4;b++){
			if(s[1]=='?'){
				f[1][a][a][b]=1;
			}
			else{
				int d=get(s[1]);
				if(d==a) f[1][a][a][b]=1;
			}
		}
	}
	for(int i=2;i<=n;i++){
		for(int a=0;a<4;a++){
			for(int b=0;b<4;b++){
				for(int c=0;c<4;c++){
					//(c...)(a..b)
					if(s[i]=='?'){
						for(int d=0;d<4;d++){
							if(b==c) f[i][d][d][a]+=f[i-1][a][b][c],f[i][d][d][a]%=mod;
							//(c(b,b==c)...)(a...b) -> (a...)(d...d(b->d))
							if(b!=d) f[i][a][d][c]+=f[i-1][a][b][c],f[i][a][d][c]%=mod;
							//(c...)(a...b) -> (c...)(a...d(b->d))
						}
					}
					else{
						int d=get(s[i]);
						if(b==c) f[i][d][d][a]+=f[i-1][a][b][c],f[i][d][d][a]%=mod;
						if(b!=d) f[i][a][d][c]+=f[i-1][a][b][c],f[i][a][d][c]%=mod;
					}
				} 
			} 
		}
	}
	int ans=0;
	for(int i=0;i<4;i++){
		for(int j=0;j<4;j++){
			ans+=f[n][i][j][j],ans%=mod;
		}
	}
	cout<<ans;
}
```
