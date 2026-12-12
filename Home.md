# CloudFibo 文档中心

CloudFibo 提供 Docker Compose 单机部署方案。当前已验证的离线版本为 **v3.5.5-build.2026121202**（2026-12-12）。

## 部署与下载

- [Docker Compose 离线部署指南](https://github.com/happygnip/cloudfibo/wiki/Docker-Compose)
- [仓库部署文档](https://github.com/happygnip/cloudfibo/blob/main/docs/DEPLOYMENT.md)
- [部署目录包（tar.gz）](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202.tar.gz)
- [离线镜像包（约 2.6 GiB）](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202.tar)
- [镜像清单](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202-images.txt)
- [SHA-256 校验文件](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202-SHA256SUMS.txt)

请下载同一版本的全部四个文件，先校验，再解压部署目录包；Docker 镜像 tar 文件由部署脚本导入。目标机需预先具备 Docker Engine、Compose 插件和 OpenSSL。

## License 与支持

- [License 申请流程](https://github.com/happygnip/cloudfibo/blob/main/docs/LICENSE_REQUEST.md)
- [社区讨论](https://github.com/happygnip/cloudfibo/discussions)
- [安全报告](https://github.com/happygnip/cloudfibo/blob/main/SECURITY.md)

安装包不包含客户 License、运行时密码或签发私钥。正式使用需配置可信签发公钥并导入与当前实例指纹匹配的有效 License。
