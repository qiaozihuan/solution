跟题解区不一样的做法：如果没有找到结论应该如何通过这题？

## 思路
令 $cnt_{u,v}$ 表示既跟 $u$ 有连边又跟 $v$ 有连边的点的数量，显然有四元环当且仅当存在两个不同的点 $u,v$ 使得 $cnt_{u,v}\ge2$。

对于每次修改，暴力 $O(n)$ 维护 $cnt$ 数组是简单的，那接下来问题就是如何预处理出 $cnt$。

我们发现预处理需要找到所有的 $u,v,w$ 使得 $u,v,w$ 两两不同且 $u,v$ 之间有连边，$v,w$ 之间有连边，给 $cnt_{u,w}$ 加 1。令度数 $< \sqrt n$ 的点为 $0$ 类点，其余的点为 $1$ 类点。我们发现，当 $v$ 为 $0$ 类点时，暴力遍历所有的 $u,v,w$ 三元组是可以 $O(n^2)$ 做的。当 $v$ 为 $1$ 类点时，$u,w$ 之间有任何一个也是 $1$ 类点的三元组也是可以 $O(n^2)$ 遍历的。那接下来问题就变成了，如何遍历 $v$ 为 $1$ 类点，且 $u,w$ 均为 $0$ 类点的三元组。

容易发现，这种三元组其实根本不需要统计。因为这些三元组所在的四元环必定形如：$0$ 类点，$1$ 类点，$0$ 类点，$1$ 类点这样四个点顺次相连。在这种四元环中必定存在两个三元组 $u,v_0,w$ 和 $u,v_1,w$ 使得 $v_0,v_1$ 为 $0$ 类点，$u,w$ 均与 $v_0,v_1$ 相连。所以上面那种无法处理的三元组不用遍历。

时间复杂度 $O(n^2+nq)$。

## 代码

```
#include<bits/stdc++.h>
using namespace std;
int read()
{
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9') w=ch=='-'?-1:1,ch=getchar();
	while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
	return s*w;
}
const int mxn=10005;
bool a[mxn][mxn],typ[10010];
vector<int>v[2];
int du[10010],num;
char s[mxn];
int nxt[10010];
int cnt[10005][10005];
int main()
{
	int n=read(),q=read();
	for(int i=1;i<=n;i++)
	{
		scanf("%s",s);
		for(int j=0;j<n;j++)
			a[i][j+1]=((s[j>>2]-'0')>>(j&3))&1,du[i]+=a[i][j+1];
        if(du[i]*du[i]>=n) typ[i]=1;
        v[typ[i]].push_back(i);
        //cerr<<i<<" "<<typ[i]<<"ttt\n";
	}
    for(int i:v[0]){
        int head=0,lst=0;
        for(int j=1;j<=n;j++){
            nxt[j]=0;
            if(a[i][j]){
                if(head==0){
                    head=j;
                }
                nxt[lst]=j;
                lst=j;
            }
        }
        for(int j=head;j;j=nxt[j]){
            for(int k=head;k;k=nxt[k]){
                if(j!=k){
                    //cerr<<j<<" "<<k<<" "<<cnt[3][4]<<" "<<num<<"eeee\n";
                    cnt[j][k]++;
                    if(cnt[j][k]==2) num++;
                }
            }
        }
    }
    for(int i:v[1]){
        for(int j:v[1]){
            for(int k:v[0]){
                if(a[i][j]&&a[i][k]){
                    cnt[j][k]++;
                    if(cnt[j][k]==2) num++;
                    cnt[k][j]++;
                    if(cnt[k][j]==2) num++;
                }
            }
            for(int k:v[1]){
                if(a[i][j]&&a[i][k]&&j!=k){
                    cnt[j][k]++;
                    if(cnt[j][k]==2) num++;
                }
            }
        }
    }
	for(int i=1;i<=q;i++)
	{
        //cerr<<i<<" "<<num<<'\n';
		int a1=read(),a2=read();
		if(a[a1][a2]){
            for(int j=1;j<=n;j++){
                if(a[a1][j]&&j!=a2){
                    if(typ[a1]==0||typ[j]||typ[a2]){
                        cnt[a2][j]--,cnt[j][a2]--;
                        if(cnt[a2][j]==1)num--;
                        if(cnt[j][a2]==1) num--;
                    }
                }
                if(a[a2][j]&&j!=a1){
                    if(typ[a2]==0||typ[j]||typ[a1]){
                        cnt[a1][j]--,cnt[j][a1]--;
                        if(cnt[a1][j]==1) num--;
                        if(cnt[j][a1]==1) num--;
                    }
                }
            }
        }else{
            for(int j=1;j<=n;j++){
                if(a[a1][j]&&j!=a2){
                    if(typ[a1]==0||typ[j]||typ[a2]){
                        cnt[a2][j]++,cnt[j][a2]++;
                        if(cnt[a2][j]==2)num++;
                        if(cnt[j][a2]==2) num++;
                    }
                }
                if(a[a2][j]&&j!=a1){
                    if(typ[a2]==0||typ[j]||typ[a1]){
                        cnt[a1][j]++,cnt[j][a1]++;
                        if(cnt[a1][j]==2) num++;
                        if(cnt[j][a1]==2) num++;
                    }
                }
            }
        }
        a[a1][a2]^=1;
        a[a2][a1]^=1;
        if(num>0) puts("Yes");
        else puts("No");
	}
}

```
