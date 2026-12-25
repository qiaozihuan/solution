# P1817 Solution

## 题意
 
对一个 $N*M$ 的网格进行染色

1. 要求黑色格子互相连通，白色格子互相连通。

2. 要求至少有一个黑色格子贴边，至少有一个白色格子贴边。

## 思路

注意到 $N,M$ 范围极小，考虑**爆搜打表**

枚举**黑白方格分割线**，将一张图分成两个部分。

直接**枚举+大法师**

## 注意

要空出一个点，保证存在两个颜色

最终方案数要乘二，使得两种颜色互换的方案数被考虑

## 打表程序
**由于复杂度较大，当 $n=7,m=8$ 时程序的运行时间会比较长**
```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
#define ll long long
#define f(i,j,k) for(int i=j,K=(k);i<=K;i++)
using namespace std;
int n,m,vis[10][10];
int fx[4]={1,0,-1,0};//方向数组 
int fy[4]={0,1,0,-1};
ll ans;//不开会导致爆int 
void dfs(int x,int y){
	if(x<1||n<=x||y<1||m<=y){ //构造完成 
		ans++;
		return;
	}
	
	vis[x][y] = 1;
	int i;
	f(i,0,3)
		if(vis[x+fx[i]][y+fy[i]]==0) //没走过 
			dfs(x+fx[i],y+fy[i]);
	
	vis[x][y] = 0;//回溯 
}
int main(){
	for(n=1;n<=7;n++){
		for(m=1;m<=8;m++){
			ans=0;
			//枚举分割线 
			f(i,1,n-1){
				memset(vis,0,sizeof(vis));//初始化
				vis[i][0] = 1;
				dfs(i,1);
			}
			f(i,1,m-1){
				memset(vis,0,sizeof(vis));
				vis[0][i] = 1;
				dfs(1,i);
			}
			printf("else if(n==%d&&m==%d)cout<<%lld;\n",n,m,2*ans);
			//自行删除第一个else 
		}
	}
		
	
	return 0;
}
```
## 最终程序
```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
using namespace std;
int n,m;
int main(){
	cin>>n>>m;
	if(n==1&&m==1)cout<<0;
	else if(n==1&&m==2)cout<<2;
	else if(n==1&&m==3)cout<<4;
	else if(n==1&&m==4)cout<<6;
	else if(n==1&&m==5)cout<<8;
	else if(n==1&&m==6)cout<<10;
	else if(n==1&&m==7)cout<<12;
	else if(n==1&&m==8)cout<<14;
	else if(n==2&&m==1)cout<<2;
	else if(n==2&&m==2)cout<<12;
	else if(n==2&&m==3)cout<<30;
	else if(n==2&&m==4)cout<<56;
	else if(n==2&&m==5)cout<<90;
	else if(n==2&&m==6)cout<<132;
	else if(n==2&&m==7)cout<<182;
	else if(n==2&&m==8)cout<<240;
	else if(n==3&&m==1)cout<<4;
	else if(n==3&&m==2)cout<<30;
	else if(n==3&&m==3)cout<<104;
	else if(n==3&&m==4)cout<<286;
	else if(n==3&&m==5)cout<<700;
	else if(n==3&&m==6)cout<<1598;
	else if(n==3&&m==7)cout<<3488;
	else if(n==3&&m==8)cout<<7390;
	else if(n==4&&m==1)cout<<6;
	else if(n==4&&m==2)cout<<56;
	else if(n==4&&m==3)cout<<286;
	else if(n==4&&m==4)cout<<1228;
	else if(n==4&&m==5)cout<<4862;
	else if(n==4&&m==6)cout<<18368;
	else if(n==4&&m==7)cout<<67206;
	else if(n==4&&m==8)cout<<240180;
	else if(n==5&&m==1)cout<<8;
	else if(n==5&&m==2)cout<<90;
	else if(n==5&&m==3)cout<<700;
	else if(n==5&&m==4)cout<<4862;
	else if(n==5&&m==5)cout<<32000;
	else if(n==5&&m==6)cout<<204294;
	else if(n==5&&m==7)cout<<1274660;
	else if(n==5&&m==8)cout<<7807790;
	else if(n==6&&m==1)cout<<10;
	else if(n==6&&m==2)cout<<132;
	else if(n==6&&m==3)cout<<1598;
	else if(n==6&&m==4)cout<<18368;
	else if(n==6&&m==5)cout<<204294;
	else if(n==6&&m==6)cout<<2228788;
	else if(n==6&&m==7)cout<<23896710;
	else if(n==6&&m==8)cout<<252488208;
	else if(n==7&&m==1)cout<<12;
	else if(n==7&&m==2)cout<<182;
	else if(n==7&&m==3)cout<<3488;
	else if(n==7&&m==4)cout<<67206;
	else if(n==7&&m==5)cout<<1274660;
	else if(n==7&&m==6)cout<<23896710;
	else if(n==7&&m==7)cout<<441524056;
	else if(n==7&&m==8)cout<<8056291934;
	return 0;
}

```
