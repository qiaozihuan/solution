## 思路

考虑记忆化搜索。定义 $f[i][j][k]$ 为到达坐标 $(i,j)$ 时还剩下 $k$ 次连跳次数的能拿收益最大。

所以当到达一个点的时候接下来有两种选择，跳与不跳。

如果选择不跳的话，就判断现在是否在空中，如果在空中，就往右下搜，否则在地面上的话，就往右搜。

跳起来上升的那一段可以直接用一个循环语句，来提前处理出可获得的收益以及是否合法，然后搜索跳跃的最高点即可。

## 警钟

最高点是算作下落过程的，题意描述较为模糊。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10,INF=0x3f3f3f3f;
int n,m,ch,ct,a[N][21],f[N][21][6],ans=-INF,ant,anh,mat,h;
int dfs(int x,int y,int t){
	if(x>n) return 0;
	if(a[x][y]==-1) return -INF;
	if(f[x][y][t]!=-1) return f[x][y][t];
	int num=-INF;
	if(y==1) t=mat;
	if(t>0&&y+h<=m){//尝试跳跃 
		int i,sum=0;
		bool flag=1;
		for(i=1;i<h;i++){
            if(a[x+i][y+i]==-1){
				flag=0;
				break;
			}
            sum+=a[x+i][y+i];
        }
        if(flag) num=sum+dfs(x+h,y+h,t-1);
	}
	//常规往后走 
	num=max(num,dfs(x+1,y-(y!=1),t));
    f[x][y][t]=num+a[x][y];
	return f[x][y][t];
}
int main(){
	int i,j,sum;
	cin>>n>>m>>ch>>ct;
	for(i=1;i<=m;i++){
		for(j=1;j<=n;j++){
			cin>>a[j][i];
		}
	} 
	for(mat=1;mat<=5;mat++){
		for(h=1;h*mat<m;h++){
			memset(f,-1,sizeof(f));
			sum=dfs(0,1,mat)-((mat-1)*ct+(h-1)*ch);
			if(sum>ans){
				ans=sum;
				ant=mat;
				anh=h;
			}
		}
	}
	if(ans>=0) cout<<ans<<" "<<ant<<" "<<anh;
	else cout<<"mission failed";
	return 0;
}
```
