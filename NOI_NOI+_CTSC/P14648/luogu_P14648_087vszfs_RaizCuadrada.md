是一道好题。

## 思路

前置芝士：字典树 Tire+倍增 LCA。

将每个字符串插入字典树，贪心模拟过程。

假设现在位于 $u$ 的子树上，因为要使用 `TAB` 只会使用到上一次的网址，因此我们考虑上一次在 $u$ 的兄弟 $v$ 的子树中哪一个单词转移过来，我们遍历完 $v$ 一定最后一个字符串一定是最深的。设 $v$ 中最深的为 $mx_v$，当前串长度为 $l_u$，公共前缀长度为 $p$。

如果按下 `TAB` 键，则 `BACKSPACE` 次数为 $mx_v-p$，则需要的步数为 $1+mx_v-p+l_u-p=1+mx_v+l_u-2\times p$，如果一个个字符打的步数为 $l_u$，则能省的步数为 $l_u-mx_v-l_u+2\times p-1=2\times p-mx_v-1$。

因为字典树就是按照前缀建树的，因此 $p$ 没得选，同一子树固定，则要省的最多，只能使 $mx_v$ 最小。

于是得出结论，我们按照 $mx$ 升序排序，每次都可以使用前一个兄弟的 $mx$。

因此我们将儿子中最大的 $mx$ 放在最后（相当于去除了他的贡献），其余的爱怎么排怎么排，省去的都是一样的。

贪心分配好字符串的输入顺序了，接下来就是输入了。

如果是第一个字符串，则将答案加上字符串和 `E`。

否则比较以下那两种方式所需要的步数更少。

1. 从上一个兄弟转移过来（求 LCA，得到二者的距离判断即可）。
2. 直接一个个字母打。

如果看懂以上讲解的自己打出代码即可，以下供还未完全理解的观看。

## 代码

插入字典树：

```cpp
void insert(int x) {
  	int u=0;
  	for(int i=0;i<s[x].size();i++) {
  		int o=s[x][i]-'a'+1;
  		if(!son[u][o])son[u][o]=++idx,d[idx]=d[u]+1;
  		u=son[u][o];
  	} //d 表示深度
  	maxn[u]=s[x].size();
    ed[x]=u; //当前字符串从那个节点结束
    nd[u].push_back(x); //从这个节点结束的字符串有哪些
}
```

dfs 预处理倍增和求 LCA 代码就不放了。

进行字符串输入排序：

```cpp
void update(int x){
    vector<int>tmp;
    int maxSon=-1,maxMx=-1;
    for(int i=1;i<=26;i++)
        if(son[x][i]){
            tmp.push_back(son[x][i]);
            if(maxn[son[x][i]]>maxMx){
                maxMx=maxn[son[x][i]];
                maxSon=son[x][i];
            }
        }
    if(maxSon!=-1){
        tmp.erase(find(tmp.begin(),tmp.end(),maxSon));
        tmp.push_back(maxSon);
    } //去除最大 mx, 其他随意
    for(int u:nd[x])id[++cnt]=u; //新顺序映射
    for(int u:tmp)update(u);
}
```

逐个处理输入：

```cpp
for(int i=1;i<=cnt;i++){
    if(i==1)ans+=s[id[i]];
    else{
        int fa=lca(ed[id[i-1]],ed[id[i]]);
        if(d[ed[id[i]]]<=d[ed[id[i-1]]]+d[ed[id[i]]]-d[fa]*2+1){
            ans+=s[id[i]];
        }
		else{
			ans+='T';
			for(int j=1;j<=d[ed[id[i-1]]]-d[fa];j++)ans+='B';
    		for(int j=s[id[i]].size()-(d[ed[id[i]]]-d[fa]);j<s[id[i]].size();j++)
            ans+=s[id[i]][j];
		}
    }
	ans+='E';
}
```

##### 完结撒花。
