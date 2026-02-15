# D030 pro 知识图谱科研文献论文推荐系统vue+django+Neo4j的知识图谱|论文本文相似度推荐|文献分类|协同过滤

>完整项目收费，可联系QQ: 81040295 微信: mmdsj186011 注明从github来的，谢谢！
也可以关注我的B站： 麦麦大数据 https://space.bilibili.com/1583208775
>关注B站，有好处！

📑 编号：D030  pro
📑 vue+django+neo4j+mysql 前后端分离架构、图数据库
📑 文献知识图谱：综合查询、作者、刊物、文献、关键词等关系
📑 **协同过滤推荐算法**实现科研论文文献推荐
📑 **基于机器学习的文献分类**
📑 **基于文献相似度的推荐算法** 【基于摘要、关键词等文本向量嵌入】
📑 数据大屏、刊物分析可视化、词云分析
📑 文献收藏、评分、摘要、关键词
📑 文献管理、用户管理、权限管理、个人设置
📑 爬虫：selenium接管浏览器爬取ZW论文文献数据
## 1 视频演示
[video(video-TdC2TS4o-1740791235490)(type-bilibili)(url-https://player.bilibili.com/player.html?aid=113469579856392)(image-https://i-blog.csdnimg.cn/img_convert/7edb8cf6f48e40bf0b57767aff058c0b.jpeg)(title-论文推荐vue+Neo4j知识图谱科研文献推荐系统vue+django框架，基于Neo4j的知识图谱)]
## 2系统总体设计
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/34b54f283dd644eda10fc31088c41a9f.png)
### 2.1 功能模块图
采用neo4j图数据库存储论文文献的关系，数据获取采用爬虫爬取网络论文数据。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c737d6c33d9c4b3f81b6c786ea603c34.png)
### 2.2 系统架构图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5255425320a449a69d70d6f81035cf88.jpeg)
## 3功能介绍
vue + django + neo4j + mysql 来实现的人工智能文献可视化分析系统，具有推荐功能（基于用户和物品的协同过滤推荐算法）、前端采用vuetify + vue2.6 来做，后端使用django restframework 轻松实现增删改查，其中neo4j 存储的是人工智能文献的知识图谱，有文献名、来源刊物、分类、作者等节点以及他们之前的关系，在系统内可以进行图谱的可视化，这部分集成了echarts的关系图来实现，同时可以进行检索， 系统的其他功能方面，可以对论文进行收藏，评分，以及基于echarts 的多种可视化分析，包括刊物分析、词云分析、下载量、引用量等分析。
### 3.1 文献爬虫
第一步是数据采集方面也就是数据爬虫，是通过selenium来读取中国知网数据进行采集的，存储到mysql中，然后通过编写python脚本，通过py2neo 构建知识图谱到neo4j中。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e9e2ca9728de4a71b884a6b5f7c6a132.jpeg)
### 3.2 知识图谱构建
利用python编写代码，构建知识图谱，对知识图谱的构建过程添加进度显示，方便用户进行观察。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b488dbc0c6f940de980807059865a87a.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1bbccfd0bd5b4f8da8d0aaa0944e7102.png)
构建好的neo4j界面从localhost:7474进行访问：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f7e26f890f7f4cbf84b0f81cdea2cafa.jpeg)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0d469f5f00894ce5a7bd3a6c6a06e9f9.jpeg)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f47999b826c045c19e9ebeb508ff71a7.png)
### 3.3 登录与注册
本系统的登录是使用一个Vue界面来完成的
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c414eb5561b24e83af10505950e2608e.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/600061d754b248bfa374ef7d5f4de430.png)
### 3.4 论文检索
可以通过文献名称模糊搜索，还可以通过类型来筛选，还带有分页功能
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6153423d2a3640e1b7f997f011a08a3e.png)
### 3. 5 知识图谱可视化
人工智能文献的知识图谱，有文献名、来源刊物、分类、作者等节点以及他们之前的关系
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/84c2ddf808a24b1aba93be44bf44e622.png)
### 3.6 文献推荐
 使用v-card实现了文献的展示，包含了图片、文献名称、来源刊物、类型、还有发表实现，在卡片下方使用绝对定位设置了2个按钮，一个是查看详情，一个是收藏按钮（这个实际上是一个封装的vue componnent 和文献检索时看到的论文卡片是一样的，是一个代码的复用。）
点击查看详情，可以前往详情页面进一步查看其他扩充信息，比如论文的评分、被下载量、引用量、关键词等，通过链接还可以跳转到知网的原始页面。
另外推荐算法和结合了**基于文本嵌入的推荐算法**，也就是基于论文文献摘要内容来进行相似度的推荐
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c6f148298cc34f70a65d50d82ffadd31.png)
### 3.7  文献详情 / 文献收藏
在文献的卡片上点击收藏后，就可以在文献评分的界面中看到这个文献，在这边可以查看和修改对文献的评分，也可以删除收藏的文献（点最右侧的红心按钮）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/60670e5d1d3142ccbe36e9b5d7710802.png)
特别需要说明的是在详情页面的右侧还会展示**相关性的文献，我们利用文本的相似度，计算最相似的文献五个**，在右侧予以显示，并且会显示相似度白分别是多少，点击链接，则可以跳转到这个页面去呢。
文献的收藏：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5d2b4c4b6a2846279380a3b3b64b3f80.png)
评分功能：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/49ed3b93419f489e8e4f4c9219d282a7.png)
### 3.8 文献分类
利用决策树和朴素贝叶斯两种机器学习算法，输入参数，进行文献分类的预测，效果如下图所示：
**决策树文献分类**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/85417c8e1a5a45bf9712419561f9e296.png)

**朴素贝叶斯文献分类**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ba9a720328414ba7a3e5e0a50f997a67.png)
### 3.9 可视化分析 （数据大屏 、刊物分析、词云分析）
包含数据大屏、刊物分析、词云分析
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f105697f73104017b83a5d635e5986af.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/73a98428da8f421988fa8e3dd2b24ef0.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4b02e01ab7f148d79679c57beaf2ed0c.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7006d352ef1049ecb729dc7466a830e1.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/489733f247ce4c03ace86245ee08f792.png)
### 3.10 个人设置
包含个人信息修改和密码修改功能，做在一个vue界面中，通过v-tabs实现两个功能的切换，短信修改使用阿里云的短信验证码来进行校验。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/47a2413850b34bbeb73a716ed139a135.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/80cc439e852d4d699a312aa9b8ea159c.png)
### 3.11 文献管理 (管理员功能)
通过v-datatable 实现文献数据的增删改查，不过需要注意的是我们系统的主要数据都是来源于书爬虫，这个是给管理员用的功能
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0f8170843c49463b86e1881f784940cf.png)
### 3.12 用户管理与权限 (管理员功能)
通过v-datatable 实现用户数据的增删改查，这个是给管理员用的功能，用户的权限对应可以看到什么菜单，
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fb7f1d9be9fd45f6a7d7a8977741d34b.png)
### 4.1 代码介绍
以下是一个基于TF-IDF和余弦相似度的文本相似度推荐算法的Python实现。该算法首先通过TF-IDF向量化文献摘要，然后计算向量间的余弦相似度，最后为每篇文献推荐相似度最高的文献。
### 4.2 流程图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ad251631dec54c9094a90dbd9f63136e.png)

### 4.3 核心代码
```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

def load_papers(file_path):
    """加载文献数据，返回标题、摘要和ID"""
    papers = pd.read_csv(file_path)
    return papers['title'], papers['abstract'], papers['id']

def compute_similarity(abstracts):
    """计算文本间的相似度矩阵"""
    vectorizer = TfidfVectorizer(stop_words='english')
    tfidf_matrix = vectorizer.fit_transform(abstracts)
    return cosine_similarity(tfidf_matrix, tfidf_matrix)

def recommend_papers(similarity_matrix, papers_id, current_id, top_n=5):
    """为指定文献推荐相似文献"""
    idx = papers_id.tolist().index(current_id)
    scores = list(enumerate(similarity_matrix[idx]))
    scores.sort(key=lambda x: x[1], reverse=True)
    recommendations = [(papers_id[i], scores[i][1]) for i in scores if i != idx][:top_n]
    return recommendations

# 示例使用
titles, abstracts, paper_ids = load_papers('papers.csv')
similarity_matrix = compute_similarity(abstracts)

# 假设当前文献ID为123
recommendations = recommend_papers(similarity_matrix, paper_ids, 123)
print("推荐的文献:")
for paper_id, score in recommendations:
    print(f"ID: {paper_id}, 相似度: {score:.2f}")

```
