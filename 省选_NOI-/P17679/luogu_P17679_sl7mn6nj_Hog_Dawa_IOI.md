设 $f_{i,c}$ 表示正确输入了 $i$ 个单词，第 $i$ 个单词的最后一个字母为 $c$ 所需要的最小代价。   
则有 
$$f_{i,b}=\min_{ed_l=b} (f_{i-1,c}+dis_{c,st_l}+cst_l)$$   

其中，$l$ 为一个字符串，且满足它的最后一个字母为 $b$。$st_l$ 表示字符串 $l$ 的第一个字母，$ed_l$ 表示字符串 $l$ 的最后一个字母。$dis_{a,b}$ 表示两个字母在键盘上的距离。$cst_l$ 表示从字符串 $l$ 的第一个字母走到最后一个字母的距离。   

我们发现这个 $dis_{c,st_l}+cst_l$ 似乎可以合并起来。   
记 $M_{a,b}$ 表示从字母 $a$，走一个字母，走到字母 $b$ 需要的最小代价。那么所有最后一个字母为 $b$ 的 $l$ 的 $dis_{c,st_l}+cst_l$ 都可以贡献到 $M_{c,b}$。
即 $M_{c,b}=\min_{ed_l=b}\,dis_{c,st_l}+cst_l$。  
那么 $f_{i,b}=\min(f_{i-1,c}+M_{c,b})$。    

$i$ 是从 $1 \sim k$ 的，$10^9$ 承受不来。   
然后发现这个递推类似一个矩阵快速幂，是一个 $(\min,+)$ 的矩阵快速幂的形式。   

::::info[我是参考代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
using ll=long long;
int n,k,len,st[N],ed[N];
ll cst[N],ans;
int wh1[130],wh2[130];
char ch[1000005],s[5][10];
int dis(char a,char b)
{return abs(wh1[a]-wh1[b])+abs(wh2[a]-wh2[b]);}
struct matrix
{
    ll f[30][30];
    void clear()
    {
        for(int i=1;i<=26;i++)
        for(int j=1;j<=26;j++)
        {
            if(i==j) f[i][j]=0;
            else f[i][j]=1e18;
        }
    }
    matrix operator +(const matrix &t)
    {
        matrix rt;
		memset(rt.f,0x3f,sizeof(rt.f));
        for(int i=1;i<=26;i++)
        for(int j=1;j<=26;j++)
        for(int k=1;k<=26;k++)
        rt.f[i][j]=min(rt.f[i][j],
        f[i][k]+t.f[k][j]);
        return rt;
    }
}bas,rts,m;
matrix ksm(matrix a,ll b)
{
	if(b==0) return bas;
	if(b==1) return a;
	matrix rt=ksm(a,b/2);
	return rt+rt+(b&1?a:bas);
}
int main()
{
    memset(m.f,0x3f,sizeof(m.f));
    bas.clear();ans=m.f[0][0];
    scanf("%d%d",&n,&k);
    for(int i=1;i<=n;i++)
    {
        scanf("%s",ch+1+len);
        len=strlen(ch+1);
        st[i]=ed[i-1]+1,ed[i]=len;
    }
    for(int i=1;i<=3;i++) scanf("%s",s[i]+1);
    scanf("%s",s[3]+6);
    for(int i=1;i<=3;i++)
    for(int j=1;j<=9;j++)
    wh1[s[i][j]]=i,wh2[s[i][j]]=j;
    for(int i=1,wh=1;wh<=len;wh++)
    {
        if(wh==st[i]) continue;
        cst[i]+=dis(ch[wh],ch[wh-1]);
        if(wh==ed[i]) i++;
    }
    for(int i=1;i<=26;i++)
    for(int j=1;j<=n;j++)
    m.f[i][ch[ed[j]]-'a'+1]=
	min(m.f[i][ch[ed[j]]-'a'+1],
    cst[j]+dis(i+'a'-1,ch[st[j]]));
    rts=ksm(m,k);
    for(int i=1;i<=26;i++)
    for(int j=1;j<=26;j++)
    ans=min(ans,rts.f[i][j]);
    printf("%lld",ans);
}
```
