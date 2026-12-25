# P10752 [COI 2024] Sirologija
## 解析
依据题目所说的，只能向下或向右走，那么设想一下：如果此时正下方有一个洞，且洞在边缘，那么洞下面的区域是不是也和洞一样，走不到呢？

同理，正上方有点话，是洞上面的地方走不到；正右方走不到，则洞右方走不到；正左方走不到，则洞左方走不到。

故我们可以把这些“走不到”的地方全部设成洞。

再想一件事。见第三组样例，一个点正好在另一个点右上方时，该点下方的点也无法走到，也可以设成洞。

此时再看这张图，首先边界的洞群（由洞组成的八连通块）无用，不管它，只有在中心的那些会影响答案。再推推规律，中心八连通块每多一个，答案加一，故答案为所有中心八连通块数量加一。

## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2005;
int n,m,ans=1;
char s[N][N];
bool vis[N][N],flag;

int dx[]={ 1, 1, 1,-1,-1,-1, 0, 0};
int dy[]={-1, 1, 0, 0,-1, 1, 1,-1};

struct Place{
	int x,y;
};
queue<Place>q;

void change(int xx,int yy,int tx,int ty){
	if(xx+tx<1||yy+ty<1||xx+tx>n||yy+ty>m) return ;
    if(!vis[xx+tx][yy+ty]){
        vis[xx+tx][yy+ty]=1;
        q.push({xx+tx,yy+ty});
        s[xx+tx][yy+ty]='#';
    }
}
void dfs(int xx,int yy){
	if(xx==1||yy==1||xx==n||yy==m) flag=0;
	for(int i=0;i<8;i++){
		int tx=xx+dx[i],ty=yy+dy[i];
		if(tx<1||ty<1||tx>n||ty>m) continue;
		if(!vis[tx][ty]) continue;
		vis[tx][ty]=0;
		dfs(tx,ty);
	}
}
int main(){
    scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%s",s[i]+1);
		for(int j=1;j<=m;j++){
			if(s[i][j]=='#'){
				q.push({i,j});
				vis[i][j]=1;
			}
		} 
	}
	while(!q.empty()){
        int tx=q.front().x,ty=q.front().y;
		q.pop();
        if(tx==1&&ty<m) change(0,1,tx,ty);
        if(tx==n&&ty>1) change(0,-1,tx,ty);
        if(tx<n&&ty==1) change(1,0,tx,ty);
        if(tx>1&&ty==m) change(-1,0,tx,ty);
        if(s[tx+1][ty-1]=='#') change(0,-1,tx,ty),change(1,0,tx,ty);
        if(s[tx-1][ty+1]=='#') change(-1,0,tx,ty),change(0,1,tx,ty);
    }
    if(s[1][1]=='#'||s[n][m]=='#'){
    	printf("0");
    	return 0;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(vis[i][j]==1){
				vis[i][j]=0,flag=1;
				dfs(i,j);
				ans=ans+(flag==true);
			}
		}
	}printf("%d\n",ans);
    return 0;
}
```
