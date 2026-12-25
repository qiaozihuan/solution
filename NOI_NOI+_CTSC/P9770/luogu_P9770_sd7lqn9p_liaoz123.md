对于一个 $a_i$,其对于字符串 $S$ 的限制就是要求 $S[1,a_i]=s[i-a_i+1,i]$。字符串对应段相等，便是经典的倍增并查集。具体可以看加强版 [P3295](https://www.luogu.com.cn/problem/P3295)。

暴力并查集就是维护字符相同的集合，复杂度 $O(n^2)$。

具体地，我们设 $f_{i,j}$ 表示 $S[i,i+2^j-1]$ 所在的集合，在倍增过程中，我们只对相同的层进行并查集合并，在最后再进行下传的操作。例如 $S[i_1,i_1+2^j-1]=S[i_2,i_2+2^j-1]$，那么我们便将 $f_{i_1,j}$ 和 $f_{i_2,j}$ 合并。

在最后的下传过程中，假设 $f_{i,j}=x$，那么说明：  
$S[i,i+2^j-1]=S[x,x+2^j-1]\to S[i,i+2^{j-1}-1]=S[x,x+2^{j-1}-1],S[i+2^{j-1},i+2^{j}-1]=S[x+2^{j-1},x+2^{j}-1]$。

那么就转化成了低一层的问题，像之前那样进行合并，最终合并到 $2^0$ 层，我们就得到了底层的并查集。

构造方案只要从前往后构造即可，贪心地让字典序小的字符排在前面。

复杂度 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
int cnt,a[N],fa[N][20],vis[N],n,cc;
int find(int x,int y){
	return fa[x][y]==x?x:fa[x][y]=find(fa[x][y],y);
}
void change(int l,int r,int x,int y){
	for(int i=18;i>=0;i--){
		if(l+(1<<i)-1>r)continue;
		fa[find(l,i)][i]=find(x,i);
		l+=(1<<i);x+=(1<<i);
	}
}
int main(){
	cin>>n;
	for(int j=0;j<=18;j++)
	for(int i=1;i+(1<<j)-1<=n;i++)fa[i][j]=i;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(!a[i])continue;
		change(1,a[i],i-a[i]+1,i);
	}
	for(int i=18;i>=1;i--)
	for(int j=1;j+(1<<i)-1<=n;j++){
		fa[find(j,i-1)][i-1]=find(find(j,i),i-1);
		fa[find(j+(1<<i-1),i-1)][i-1]=find(find(j,i)+(1<<i-1),i-1);
	}
	for(int i=1;i<=n;i++){
		if(!vis[find(i,0)])vis[find(i,0)]=++cc;
		cout<<vis[find(i,0)]<<" ";
	}
	cout<<endl;
	return 0;
}
```
