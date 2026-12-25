状态压缩的典型例题了。

设 $dp_{h,w,S}$ 为在填充高度为 $h$ 的矩形且剩余宽度为 $w$，最后一列被填充的状态为 $S$（用 $h$ 位二进制数表示）时，填多米诺的方案。

用记忆化搜索，代码更容易理解。

dfs 的时候枚举最后一列没被填的空的子集，选择这几个空放一个横着的多米诺，然后判断剩下的状态能不能全部填竖着的多米诺。如果可以就继续搜索左边一列，状态就是这一列被横着填的格子（显然）。

所以 $dp$ 的那个 $h$ 实际上是不会改变的，只不过对每个 $h$ 存一下的话，以后碰到一样 $h$ 的询问就可以直接把答案拿出来了。

记得开 `long long`。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int dp[15][15][5000];
bool check(int h,int S){//这个状态，要全部在空位里面填竖着的多米诺，是否合法 
	bool a[h+2];
	for(int i=1;i<=h;i++){
		a[i]=(S&(1<<(i-1)));
	}//把 S 拆开来
	a[h+1]=1;
	for(int i=1;i<=h;i++){
		if(!a[i]){
			if(a[i+1]){
				//出现单个空位，不合法
				return 0; 
			}else{
				//填上两个空位
				a[i]=a[i+1]=1; 
			}
		}
	}
	return 1;
}
int dfs(int h,int w,int S){//高度，剩余宽度，最右侧一列状态 
	if(dp[h][w][S]!=-1)return dp[h][w][S];//搜索过这个状态了
	if(w==1)return dp[h][w][S]=check(h,S);//只剩一列，就不能横着填啦，直接 check 一下走人
	//枚举这一列所有填的方案
	//先填横的，填完后看竖着的能不能填进来，如果不能则状态不合法
	int ans=0;
	for(int i=0;i<(1<<h);i++)if(!(i&S)){
		if(check(h,(S|i))){
			ans+=dfs(h,w-1,i);//左边被占用的其实就是这一列横着填的 
		}
	}
	return dp[h][w][S]=ans;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int h,w;
	memset(dp,-1,sizeof(dp));
	while(cin>>h>>w&&h+w){
		cout<<dfs(h,w,0)<<endl;
	}
	return 0;
}
```
