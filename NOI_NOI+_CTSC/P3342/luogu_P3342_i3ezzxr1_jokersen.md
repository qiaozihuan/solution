为符合习惯，下文的 $n$ 为题面中的 $a$，而 $m$ 才是题面中的 $n$。

对与每个方向，可以直接 $\mathcal O(n)$ 扫一遍穿过的点统计答案，时间复杂度 $\mathcal O(n6^m)$。

现在问题是怎么通过输入构建出立体结构。

对于块 $a,b$ 若相邻，与 $a$ 相邻且与 $b$ 有公共相邻块的块必然不与 $a,b$ 共线。

这样排除之后剩下的块就是与 $a$ 相邻且与 $a,b$ 共线的。

要判断有无公共相邻块，如果在统计答案时做会多乘个大概 $6$ 的常数。可以预处理出 $f_{a,i}$ 表示与 $b$（记 $b$ 为与 $a$ 相邻的第 $i$ 个点）相邻且与 $a,b$ 共线的块在 $b$ 的第几个相邻块，这样就可以省去这个常数，预处理时间复杂度 $\mathcal O(n^3)$。

```cpp
#include<bits/stdc++.h>
#define N 343005
#define getc getchar
using namespace std;
bitset<N>vis;
int b[8],w[N],a[N][6],f[N][6];
int n,m,minx=INT_MAX,maxx;
void dfs(int x,int cnt){
    if(x==m) return
        minx=min(minx,cnt),
		maxx=max(maxx,cnt),void();
    vector<int>tmp;
    for(int i=0;i<6;i++){
        int lst,t,id,res=0;
        t=a[lst=b[x]][id=i];
        while(t){
            if(!vis[t]) res+=w[t],vis[t]=true,tmp.emplace_back(t);
            if(~(id=f[lst][id])) t=a[lst=t][id];else break;
        }dfs(x+1,cnt+res);
        for(auto p:tmp) vis[p]=false;
        tmp.clear();
    }
}
int main(){
	scanf("%d",&n),n*=n*n;
	for(int i=1;i<=n;i++){
        int x=0,cnt=0;
		scanf("%d ",w+i);
		if(!w[i]) b[m++]=i;
		for(char c;;){
			c=getc();
			if(c=='\n'||c==EOF){a[i][cnt++]=x;break;}
			if(c==' ') a[i][cnt++]=x,x=0;
			else x=(x<<1)+(x<<3)+(c^48);
		}sort(a[i],a[i]+6);
    }memset(f,-1,sizeof f);
	for(int i=1;i<=n;i++){
        for(int j=0;j<6;j++) if(a[i][j])
			for(int k=0;k<6;k++) if(a[a[i][j]][k]){
				bool flag=true;
				int l,r,p=a[a[i][j]][k];
				for(l=0;!a[i][l];l++);
				for(r=0;!a[p][r];r++);
				while(l<6&&r<6){
					while(l<6&&a[i][l]<a[p][r]) l++;if(l==6) break;
					while(r<6&&a[i][l]>a[p][r]) r++;if(r==6) break;
					if(a[i][l]==a[p][r]) if(l^j){flag=false;break;}else l++,r++;
				}if(flag){f[i][j]=k;break;}
			}
    }dfs(0,0),printf("%d %d",minx,maxx);
	return 0;
}
```
