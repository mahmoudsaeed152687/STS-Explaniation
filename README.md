# STS-Explaniation

Trusted policy json:
{
  "Version": "2012-10-17",
  "Statement": [
      {
          "Effect": "Allow",
          "Principal": {
              "AWS": "arn:aws:iam::AccountID:root"
          },
          "Action": "sts:AssumeRole"
      }
  ]
}

Assume Role Policy:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1658073150072",
      "Action": [
        "sts:AssumeRole"
      ],
      "Effect": "Allow",
      "Resource": "write the arn related to role u created as explained"
    }
  ]
}
