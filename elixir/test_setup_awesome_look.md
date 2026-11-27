## Setups in tests might look way better

it looks like those setups might be added in shared module or helpers to be reused

```
    setup :sign_in_admin_of_saveable_company

  ...


 defp sign_in_admin_of_saveable_company(%{conn: conn}) do
    phone = "93939393939"

    client =
      insert(:client,
        contact_details: build(:client_contact_details, phone: phone),
        contact_person: build(:client_contact_person, phone: phone)
      )

    client_user = insert(:client_user, client: client, roles: ["admin"])

    token =
      ClientUserAuth.generate_token(%{client_id: client.id, email: client_user.email})

    conn =
      conn
      |> Plug.Test.init_test_session(%{})
      |> Map.put(:params, %{"next_path" => ~p"/client"})
      |> ClientUserAuth.sign_in_without_redirect(%{token: token})

    %{conn: conn, client: client}
  end
```
