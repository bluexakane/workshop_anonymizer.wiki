
|          Tool         | Version | Description |
| --------------------- | ------- | ----------- |
| Docker Desktop        | 4.23.0  | เป็นแพลตฟอร์มซอร์ฟแวร์ที่เอาไว้สร้าง ทดสอบ หรือใช้งานแอปพลิเคชั่นที่บรรจุไว้ในคอนเทนเนอร์ ซึ่งเราจะใช้งาน Anonymizer ผ่านโปรแกรมนี้ |
| PostgreSQL Anonymizer | 1.1     | เป็น Extension ของ PostgreSQL ที่ใช้สำหรับปกปิดข้อมูลส่วนบุคคลหรือข้อมูลที่ละเอียดอ่อนในเชิงพาณิชย์จากฐานข้อมูล PostgreSQL  |

***

# วิธีดาวน์โหลดโปรแกรม

   - Docker Desktop
     - Windows: [ดาวน์โหลดและติดตั้งที่นี่](https://docs.docker.com/desktop/install/windows-install/)
     - Mac: [ดาวน์โหลดและติดตั้งที่นี่](https://docs.docker.com/desktop/install/mac-install/)
     - Linux: [ดาวน์โหลดและติดตั้งที่นี่](https://docs.docker.com/desktop/install/linux-install/)
 
   - PostgreSQL Anonymizer

     - Docker: ใช้คำสั่ง Docker Pull

      `docker pull registry.gitlab.com/dalibo/postgresql_anonymizer:latest`


***


# วิธีติดตั้งและเข้าใช้งาน


1. Launch a Postgresql Docker Container

`docker run -d -e POSTGRES_PASSWORD=x -p 6543:5432 registry.gitlab.com/dalibo/postgresql_anonymizer`

*** Check running container with "docker ps"

2. Run your container

`docker exec -it container-id bash`

*** container-id = Your Postgresql Container ID, check by:

`docker ps`

3. Launch your Postgresql Anonymizer in container. 

`psql --host=localhost --port=5432 --user=postgres`


***


# Basic Command in Postgresql

- List available databases.

`\l`

- Switch connection to a new database.

`\c dbname`

*** dbname = Your database name
- List available tables.

`\dt`

- Describe a table such as a column, type, modifiers of columns, etc.

`\d table_name`

*** table_name = Your table name

- Know all available psql commands.

`\?`

- Exit Postgresql

`\q`

or 

CTRL + Z